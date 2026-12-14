# Anyone Protocol Client Operations

## Runtime Services requireing relay sidecar

### Network
- Directory Authorities ([live job spec](./anon-da-node-live.hcl))
- Bandwidth Authorities ([sbws](../../sbws))

### Hidden Services
- Anyone DNS ([anyone-dns](../../anyone-dns/))
- Anon Check ([anon-check](../../anon-check/))
- Anon Hidden Website ([infra-services](../../infra-services/))

## Directory Authority job specs

Each DA job has two specs that share one job name, so both read the same Vault
secret. Only one runs at a time: deploying either one replaces the other.

| Spec | Renders | Use |
| --- | --- | --- |
| [anon-da-node-live.hcl](./anon-da-node-live.hcl) | `authority_certificate`, `authority_signing_key`, relay keys (including the ed25519 master key) | Normal operation and certificate renewal |
| [anon-da-node-live-provision.hcl](./anon-da-node-live-provision.hcl) | Everything above plus `authority_identity_key` | Reference for the full keyset a DA's secret holds |

The live-beta and stage specs come in the same pairs.

The daemon never reads `authority_identity_key`; only `anon-gencert` does. The
runtime spec leaves it out and sets `env = false` and `disable_file = true` in
its `vault` block, so the running container holds neither the identity key nor
a Vault token that could read it. If you deploy a `-provision` spec, redeploy
the runtime spec as soon as you are done.

## Renewing live Directory Authority certificates

The directory authorities use the v3 dir-auth key scheme: a long-term **identity
key** (offline-ish, the thing that defines the DA fingerprint / v3ident) that
certifies a shorter-lived **signing key** via an **authority certificate**. The
certificate expires (default 12 months). When it does, votes/consensus from that
DA stop being accepted until it's renewed.

Check current expiry with [check-da-certs.sh](./check-da-certs.sh):

```sh
bash operations/check-da-certs.sh   # look at the dir-key-expires lines
```

### The one rule

**Reuse the existing identity key. Do NOT generate a new one.**

Renewal = new **signing key** + new **certificate**, signed by the *same*
identity key. The DA fingerprints stay the same, so no clients or relays need
reconfiguring.

> ⚠️ Renewal never uses `anon-gencert --create-identity-key`. That flag mints a
> **brand new identity**, which is only for
> [provisioning a new DA](#provisioning-a-new-directory-authority). Using it to
> "renew" would change the DA fingerprints and break the whole network.

### Where the pieces live

For each DA, keyed off its Nomad `node.unique.id` (see
[anon-da-node-live.hcl](./anon-da-node-live.hcl)):

| What | Store | Path |
| --- | --- | --- |
| `authority_certificate` | Consul KV | `ator-network/live/dir-auth-<node-id>/authority_certificate` |
| `authority_signing_key` | Vault (kv) | `kv/live-network/anon-da-node-live/dir-auth-<node-id>` field `authority_signing_key` |
| `authority_identity_key` | Vault (kv) | same secret, field `authority_identity_key` — **read-only here, never overwrite** |

Node IDs change if a host is rebuilt, so confirm the current ones with
`consul kv get -keys ator-network/live/` before a renewal.

### Procedure (per DA)

Run from an operator box that has `docker`, and `vault` / `consul` / `nomad`
configured (`VAULT_ADDR`+`VAULT_TOKEN`, `CONSUL_HTTP_ADDR`+`CONSUL_HTTP_TOKEN`+
`CONSUL_CACERT`, `NOMAD_ADDR`+`NOMAD_TOKEN`).

Set the DA you're renewing, and use the same client image tag the live job runs
(`var.anyone_client_tag` in the hcl):

```sh
umask 077   # key files readable by you only
NODE_ID=<node-unique-id>
IMAGE=ghcr.io/anyone-protocol/ator-protocol-amd64:4be828669dd2dacffdae8abe650f56ab0de85643  # v0.4.10.2
mkdir -p renew/$NODE_ID/keys && cd renew/$NODE_ID
```

1. **Pull the existing identity key** out of Vault (this is the only thing we
   reuse):

   ```sh
   vault kv get -mount=kv -field=authority_identity_key \
     live-network/anon-da-node-live/dir-auth-$NODE_ID > keys/authority_identity_key
   ```

   Check whether it's passphrase-protected — if this prints a line, it is, and
   you'll need that passphrase in the next step:

   ```sh
   grep ENCRYPTED keys/authority_identity_key
   ```

2. **Generate a new signing key + certificate**, reusing the identity key.
   `anon-gencert` reads `./authority_identity_key` and writes
   `./authority_signing_key` + `./authority_certificate`. Note: **no**
   `--create-identity-key` flag. `-m 12` = 12-month validity.

   ```sh
   # unencrypted identity key:
   docker run -i --rm -w /keys -v "$PWD/keys:/keys" $IMAGE anon-gencert -m 12

   # OR, if the identity key is passphrase-protected, type the passphrase at the
   # prompt (read -rs keeps it out of shell history and off the screen):
   read -rs PASSPHRASE
   printf '%s' "$PASSPHRASE" | \
     docker run -i --rm -w /keys -v "$PWD/keys:/keys" $IMAGE anon-gencert -m 12 --passphrase-fd 0
   unset PASSPHRASE

   sudo chown -R "$USER:$USER" keys   # anon-gencert writes as root in the container
   ```

   Sanity-check the new validity window:

   ```sh
   grep -E 'dir-key-(published|expires)' keys/authority_certificate
   ```

3. **Publish the new certificate** to Consul:

   ```sh
   consul kv put ator-network/live/dir-auth-$NODE_ID/authority_certificate \
     "$(cat keys/authority_certificate)"
   ```

4. **Patch the new signing key** into Vault. Use `patch`, not `put`, so the
   other fields in that secret (identity key, ed25519/onion keys) are left alone.
   The `@` prefix makes Vault read the value from the file, so the key never
   appears on a command line:

   ```sh
   vault kv patch -mount=kv live-network/anon-da-node-live/dir-auth-$NODE_ID \
     authority_signing_key=@keys/authority_signing_key
   ```

Repeat 1–4 for each DA. The identity key file and all other relay keys are never
modified. When you are done, delete the `renew/` directory: it holds copies of
the identity keys.

### Roll the allocations

The job templates use `change_mode = "noop"`, so updating Consul/Vault does **not**
restart anon on its own. Restart the allocs so they re-render the new keys —
**one at a time**, since consensus needs a majority (4 of 7) of DAs up:

```sh
nomad job restart -group dir-auth-live-group anon-da-node-live
# or per alloc:  nomad alloc restart <alloc-id>
```

Verify after each:

```sh
bash operations/check-da-certs.sh   # expect fresh dir-key-expires ~12 months out
```

### Don't get caught expired again

Renew ~1 month **before** expiry so the new cert propagates while the old one is
still valid (no overlap window once it's already expired). Worth wiring
`check-da-certs.sh` into a cron/alert that warns ~30 days out.

## Provisioning a new directory authority

Only for adding a DA with a brand new identity, never for renewal. Clients and
relays trust a new DA only after it is listed in
[auth_dirs.inc](../src/app/config/auth_dirs.inc) and that list ships in a client
release.

Run from the same kind of operator box as a renewal:

```sh
umask 077   # key files readable by you only
NODE_ID=<node-unique-id of the host it will run on>
NICKNAME=<nickname>   # letters and digits only
PUBLIC_IPV4=<public-ip>
IMAGE=ghcr.io/anyone-protocol/ator-protocol-amd64:<tag the live job runs>
mkdir -p provision/$NODE_ID/keys provision/$NODE_ID/data && cd provision/$NODE_ID
```

1. **Create the identity key, signing key and certificate.** `anon-gencert`
   always encrypts a new identity key, so it needs a passphrase of at least 4
   characters. Keep the passphrase outside Vault; every renewal needs it.

   ```sh
   read -rs PASSPHRASE
   printf '%s' "$PASSPHRASE" | \
     docker run -i --rm -w /keys -v "$PWD/keys:/keys" $IMAGE \
       anon-gencert --create-identity-key -m 12 --passphrase-fd 0
   unset PASSPHRASE
   ```

2. **Create the relay keys** by starting the daemon once with networking off:

   ```sh
   cat > anonrc <<EOF
   User anond
   DataDirectory /var/lib/anon
   ORPort 9201
   DirPort 9230
   SocksPort 0
   Nickname $NICKNAME
   AgreeToTerms 1
   DisableNetwork 1
   EOF
   docker run -d --name anon-provision \
     -v "$PWD/anonrc:/etc/anon/anonrc" -v "$PWD/data:/var/lib/anon" $IMAGE
   sleep 10 && docker rm -f anon-provision
   sudo chown -R "$USER:$USER" keys data
   ls data/keys   # ed25519_*, secret_id_key, secret_onion_key, secret_onion_key_ntor
   ```

3. **Store the secrets in Vault** under the field names the job spec reads. The
   relay keys are stored base64-encoded. This is a new secret, so `put` is
   correct here:

   ```sh
   for k in ed25519_master_id_secret_key ed25519_signing_secret_key \
            secret_id_key secret_onion_key secret_onion_key_ntor; do
     base64 -w 0 data/keys/$k > data/keys/$k.b64
   done
   vault kv put -mount=kv live-network/anon-da-node-live/dir-auth-$NODE_ID \
     authority_identity_key=@keys/authority_identity_key \
     authority_signing_key=@keys/authority_signing_key \
     ed25519_master_id_secret_key_base64=@data/keys/ed25519_master_id_secret_key.b64 \
     ed25519_signing_secret_key_base64=@data/keys/ed25519_signing_secret_key.b64 \
     secret_id_key_base64=@data/keys/secret_id_key.b64 \
     secret_onion_key_base64=@data/keys/secret_onion_key.b64 \
     secret_onion_key_ntor_base64=@data/keys/secret_onion_key_ntor.b64
   ```

4. **Store the public values in Consul**:

   ```sh
   consul kv put ator-network/live/dir-auth-$NODE_ID/authority_certificate @keys/authority_certificate
   consul kv put ator-network/live/dir-auth-$NODE_ID/nickname "$NICKNAME"
   consul kv put ator-network/live/dir-auth-$NODE_ID/public_ipv4 "$PUBLIC_IPV4"
   ```

5. **Add the DA to [auth_dirs.inc](../src/app/config/auth_dirs.inc)** in the same
   format as the existing entries. `v3ident` is the `fingerprint` line of
   `keys/authority_certificate`; the last field is the relay fingerprint from
   `data/fingerprint`:

   ```sh
   grep '^fingerprint' keys/authority_certificate
   cat data/fingerprint
   ```

6. **Place it**: the host needs `meta.role = "directory-authority"` and the
   `live-network-authorities` pool, and the group `count` in the job spec goes up
   by one.

7. **Delete the `provision/` directory** once the secrets are stored.
