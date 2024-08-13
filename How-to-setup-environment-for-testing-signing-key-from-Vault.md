# TL;DR

To execute these tests successfully, you'll need:
1. Self-hosted Artifactory instance running with TLS enabled (see `security.tls` in `access.config.patch.yml`), **OR** a SaaS instance
2. Vault server running and configured with role (app role ID and secret), and permission
3. GPG public and private keys stored in Vault kv secret
4. Artifactory configured with Vault
5. Set env var `JFROG_VAULT_ID=<Vault integration name in Artifactory>`

# Details

1. Start a Vault dev server
2. Run ngrok to proxy domain name to http://localhost:8200
3. Run `make setup`
4. Add test public key and private to secret mount:
```sh
vault kv put -mount=secret signing_key public=-<< EOF
-----BEGIN PGP PUBLIC KEY BLOCK-----

mQGNBGa6hqoBDADAM1mIF2+ibcES+nP/gA6lHyRSGQ9JThQgIe18I/hQUkkM+Uji
dmJJ0uNmmc5hk+1FpR2NmmPnjNEgiV3Yu79Y+duX2QQtbclF6Nx//Z4/9cUTx2Us
...
2/QmbQXbT2HT1px3lto1oKzPCfRp1FbBJ1RqEVpZ5fIyuBeXv5pV/CsFDob21I/c
OLpKIo4CXA==
=ieBG
-----END PGP PUBLIC KEY BLOCK-----
EOF

vault kv patch -mount=secret signing_key private=-<< EOF
-----BEGIN PGP PRIVATE KEY BLOCK-----

lQVYBGa6hqoBDADAM1mIF2+ibcES+nP/gA6lHyRSGQ9JThQgIe18I/hQUkkM+Uji
dmJJ0uNmmc5hk+1FpR2NmmPnjNEgiV3Yu79Y+duX2QQtbclF6Nx//Z4/9cUTx2Us
...
nXOyvPCOk/4h817dmp0JqJi8XIABA9v0Jm0F209h09acd5baNaCszwn0adRWwSdU
ahFaWeXyMrgXl7+aVfwrBQ6G9tSP3Di6SiKOAlw=
=/yQZ
-----END PGP PRIVATE KEY BLOCK-----
EOF
```
5. Add Vault policy:
```sh
vault policy write test-policy - << EOF
path "secret/data/signing_key" {
  capabilities = ["create", "read", "update"]
}
EOF
```
6. Enable Vault AppRole:
```sh
vault auth enable approle
```
7. Create Vault role and associate the policy:
```sh
vault write auth/approle/role/artifactory \
    token_type=batch \
    secret_id_ttl=7d \
    token_ttl=7d \
    token_max_ttl=14d \
    secret_id_num_uses=40 \
    token_policies=test-policy
```
8. Read the role's ID:
```sh
vault read auth/approle/role/artifactory/role-id
```
9. Read the role's secret ID:
```sh
vault write -f auth/approle/role/artifactory/secret-id
```
10. Login with the role:
```sh
vault write auth/approle/login role_id=fc40e13c...f6505 secret_id=10acbfb1...89c97ae
```
11. Setup Vault integration in Artifactory, using ngrok hostname and the AppRole auth with `role_id` and `secret_id`. Path should be `secret`. Make note of the integration name.
12. Execute acceptance test:
```sh
JFROG_VAULT_ID=<vault integration name> TF_ACC=true go test -v -run TestAccVaultSigningKey_full ./pkg/distribution/... --count=1
```