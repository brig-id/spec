# Audit Checklist — brig·id

> **Audience:** external security auditors and advanced contributors.
> Use this checklist to guide the security review of brig·id.
> Each item references the relevant source file and function.

---

## 1. Scope

This audit covers:

| Crate / repo | Phase | Purpose |
|---|---|---|
| `brigid-crypto` (`brig-id/crypto`) | 1 | Cryptographic primitives |
| `brigid-store` | 2 | Zero-trust SQLite storage |
| `brigid-identity` | 3 | VSID computation, usernames, recovery codes |
| `brigid-webauthn` | 4 | Passkey registration and authentication |
| `brigid-oidc` | 5 | JWT issuance and validation |
| `brigid-api` | 6 | Axum HTTP server |
| `web` (`brig-id/app`) | 6 | Qwik UI, built as static (SSG) files and served by `server-seedling` |

> There is no server-rendered UI: `brig-id/app` is a static (SSG) build, and
> `core` contains no UI crate.

---

## 2. Critical Attack Vectors

### 2.1 Authentication bypass
- [ ] Can an attacker forge a WebAuthn assertion without the private key?
  - *Check:* `brigid-webauthn/src/` — assertion verification; signature verified via `webauthn-rs`
- [ ] Can an attacker replay a valid WebAuthn assertion?
  - *Check:* signature counter strictly increasing; challenge single-use
- [ ] Can an attacker bypass rate limiting on `/auth/*`?
  - *Check:* `brigid-api/src/` — `tower-governor` configuration

### 2.2 Token forgery
- [ ] Can an attacker forge an ID token without the server's Ed25519 private key?
  - *Check:* [`brigid-oidc/src/token.rs`](https://github.com/brig-id/core/blob/main/crates/brigid-oidc/src/token.rs) — `validate_token()` verifies EdDSA signature
- [ ] Can a stolen or replayed token open an account? (It should not: the API takes no ID
      token as a credential, only the session cookie: `protocol.md` §5.)
  - *Check:* [`brigid-api/src/session.rs`](https://github.com/brig-id/core/blob/main/crates/brigid-api/src/session.rs) — `AccountSession` reads only the session cookie.
- [ ] Does any ID-token claim expose a username, alias, raw DID, or other
      stable cross-RP user identifier?
  - *Check `sub`:* [`brigid-oidc/src/token.rs`](https://github.com/brig-id/core/blob/main/crates/brigid-oidc/src/token.rs) — `Claims::sub` must equal `vsid.to_string()`.
  - *Check every other claim in the issued token (`iss`, `aud`, `exp`,
    `iat`, `auth_time`, `nonce`, `jti`, plus any future additions):* none of
    them may carry a stable user-identifying value. In particular, no field
    may hold the account's or the identity's own identifier (a UUID, a
    username): a stable value anywhere in the token defeats the
    pairwise-`sub` privacy property. `iss` is issuer-side and therefore
    safe; `nonce` is the relying party's; everything else must be either
    opaque (`sub` = VSID) or random (`jti` = UUID v4). The attributes
    (`email`, `given_name`…) are there only when the person accepted to
    share them with that relying party (`protocol.md` §6).
- [ ] Is a signed-out session rejected afterwards, also after a restart?
  - *Check:* core integration test `cookie_session_check_sign_out_and_same_origin`; the
    session row is deleted at sign-out.
- [ ] Do sessions end after 1 h unused and 12 h in any case?
  - *Check:* `EncryptedStore::use_session` (`brigid-store/src/store.rs`) and the store test
    `sessions_expire_idle_and_absolute_and_end_on_sign_out`.

### 2.3 Identity correlation
- [ ] Can two relying parties correlate users via the `sub` claim?
  - *Check:* [`brigid-identity/src/vsid.rs`](https://github.com/brig-id/core/blob/main/crates/brigid-identity/src/vsid.rs) — VSID includes `client_id` in HKDF `info`
- [ ] Can two identities of one account be linked through their `sub` at one relying party?
  - *Check:* `brigid-identity` test `different_identity_different_vsid`; the VSID input is
    the identity's UUID, nothing shared between identities

### 2.4 Storage compromise
- [ ] Does a raw SQLite dump reveal any readable secrets?
  - *Check:* `brigid-store/src/store.rs` — all `insert_*` functions encrypt before write
- [ ] Is the nonce unique per ciphertext?
  - *Check:* `brigid-crypto/src/aes.rs` — nonce generated via `OsRng` per call

### 2.5 Key material exposure
- [ ] Can the `BRIGID_MASTER_KEY` appear in logs, errors, or panics?
  - *Check:* grep for `BRIGID_MASTER_KEY` in non-config code — must be absent
- [ ] Is key material zeroized on drop?
  - *Check:* `brigid-crypto` — `Secret<T>` wrapper, `ZeroizeOnDrop` on `SigningKey`

### 2.6 XSS and injection
- [ ] Does the server emit a strict `Content-Security-Policy` header?
  - *Check:* two policies, see `security-model.md` §4.6. API responses:
    `brigid-api/src/router.rs` (`build_router()`), `default-src 'none'`. UI
    responses: `server-seedling/src/ui.rs` (`apply_ui()`, `policy()`),
    applied after the interface is attached as the fallback so that it covers it.
- [ ] Does the CSP include `unsafe-inline` for scripts or styles?
  - *Check:* it cannot. `policy()` allows the inline `<script>`/`<style>`
    blocks of the Qwik build by `'sha256-…'` hash, read from the build's
    `csp-hashes.json` (written by `app`'s `scripts/csp-hashes.mjs`) and
    embedded with the interface. Without that manifest the interface is not
    served: a release build fails, a directory is refused at start (test
    `the_policy_names_no_origin_and_allows_no_inline_code`). Request `/` on
    the instance under audit and read the `Content-Security-Policy` header.
- [ ] Does the interface, or its policy, name any origin but the server's own?
  - *Check:* it must not (`interface.md` §1). `policy()` (`server-seedling/src/ui.rs`) and its
    test `the_policy_names_no_origin_and_allows_no_inline_code`; in `app`, `scripts/check-origins.mjs`
    over the built files, with its short list of allowed names.
- [ ] Can an attacker inject HTML into rendered pages?
  - *Check:* there is no server-rendered HTML — the UI is a Qwik static
    (SSG) build served as-is by `server-seedling`; Qwik's JSX escapes all
    dynamic values by default at build time.

### 2.7 Transport security
- [ ] Which TLS versions are accepted?
  - *Check:* TLS 1.2 and 1.3, in both setups (`security-model.md` §4.1):
    Caddy's defaults in the reference deployment, rustls' defaults when
    `seedling` terminates TLS itself
    ([`server-seedling/src/main.rs`](https://github.com/brig-id/server-seedling/blob/main/src/main.rs),
    `RustlsConfig::from_pem_file()`). TLS 1.3 is not enforced as a minimum.
- [ ] Is OpenSSL in the dependency tree?
  - *Check:* `cargo tree -i openssl-sys` — present as transitive dep of webauthn-rs-core (X.509 attestation parsing); must NOT be used for TLS (`cargo deny check bans` confirms)

### 2.8 MASTER_KEY rotation
- [ ] Does `rotate-key` roll back entirely on partial failure (no half-migrated database)?
  - *Check:* `brigid-store/src/store.rs` — `rotate_master_key()` runs the full
    re-encryption (both `users` and `webauthn_credentials`) inside a single
    `sqlx` transaction; test `rotate_master_key_rolls_back_entirely_on_partial_failure`
    inserts a malformed credential blob mid-rotation and asserts the *whole*
    transaction reverts, including already-processed rows.
- [ ] Can the old master key still decrypt data after a successful rotation?
  - *Check:* must fail — test `rotate_master_key_old_key_can_no_longer_decrypt`
- [ ] Does `seedling rotate-key` accept key material via `argv`, an environment
      variable, or stdin (any of which would defeat the `ps`/shell-history
      protections `operations.md` §1 relies on)?
  - *Check:* `server-seedling/src/main.rs` — `Command::RotateKey { old, new }`
    accepts only file paths (`PathBuf`), read via `MasterKey::from_file`;
    the subcommand does not call `MasterKey::from_env` at all, since both
    the old and new key are needed simultaneously and only one can occupy
    `BRIGID_MASTER_KEY`.
- [ ] Does a rotation leave VSIDs and issued tokens unchanged?
  - *Check:* the VSID secret and the OIDC signing keys are stored and
    re-encrypted by `rotate_master_key()` (`server_secrets`, `oidc_keys`).
    `server-seedling`'s test `rotate_key_cli_round_trip_login_works_with_new_key`
    signs in before and after `rotate-key` and compares the `sub`;
    `brigid-store`'s `vsid_secret_survives_a_master_key_rotation` covers the
    store alone.

---

## 3. Code Review Checklist

### Cryptography
- [ ] No hardcoded keys or test vectors in non-test code
- [ ] All `unwrap()` calls on crypto paths are justified or replaced with `?`
- [ ] Nonces generated via `OsRng`, never deterministic or counter-based
- [ ] HKDF `info` field is set for every derived key (domain separation)

### WebAuthn
- [ ] RP ID is strict (exact match to `domain` config, no suffix matching)
- [ ] Challenge TTL is enforced (challenges expire)
- [ ] Attestation is not requested (`attestation: "none"`); confirm no code path relies on it

### OIDC
- [ ] `exp` is always set and checked
- [ ] `jti` is always generated (UUID v4)
- [ ] `aud` is verified against `expected_client_id`
- [ ] `email_verified` is `false` in every token that carries `email`: no server sends mail
      in v1, so none can confirm an address (`model.md` §3)
  - *Check:* `brigid-api`'s integration test
    `an_application_receives_an_attribute_only_once_its_exact_value_was_accepted`
- [ ] *(once built — `protocol.md` §6, clients that describe themselves)* fetching a client
      document or its `jwks_uri` refuses special-use addresses on the address actually
      connected to (DNS rebinding included), follows no redirect, reads at most 5 KiB, and
      never caches an error
- [ ] *(same)* a redirect URI off the `client_id`'s origin is refused, except the loopback
      and reversed-host scheme of a native client; a `private_key_jwt` client cannot fall
      back to no authentication
- [ ] *(same)* the linking page shows the `client_id`'s host, never only the declared name

### HTTP
- [ ] All `/auth/*` and `/account/*` routes are behind a rate limiter (ceremonies:
      20 req/min; session routes: 60 req/min), and behind a reverse proxy the limit is per
      client (`security.trust_forwarded_for`), not per proxy
- [ ] *(once built — `model.md` §7, limits)* no setting raises a limit past its maximum in
      the code, from the interface or from the machine; the client addresses counted for
      sign-up are stored only as a keyed hash and deleted after a day
- [ ] The account's routes send no `Access-Control-Allow-Origin`; only `/token`, the keys
      and discovery answer `*`, without credentials
- [ ] `X-Content-Type-Options: nosniff` is set
- [ ] `X-Frame-Options: DENY` is set
- [ ] `Strict-Transport-Security` is set
- [ ] The session cookie is `__Host-`, `HttpOnly`, `Secure`, `SameSite=Strict`
- [ ] Every non-GET request on `/auth/*` and `/account/*` requires this server's `Origin`
- [ ] No endpoint takes a `user_id`: the account always comes from the session

### Deployment (server-seedling)
- [ ] Binary refuses to start if `BRIGID_MASTER_KEY` (or `BRIGID_MASTER_KEY_FILE`)
      is absent, is not a 64-character ASCII hex string, or does not decode to
      exactly 32 bytes (see `security-model.md` §6 and `operations.md` for the
      authoritative loader contract)
- [ ] `BRIGID_MASTER_KEY` does not appear in startup logs
- [ ] Container runs as non-root (`nonroot:nonroot`)
- [ ] Docker image is distroless (no shell, no package manager)
- [ ] Container filesystem is read-only (`read_only: true` in compose)
- [ ] `BRIGID_MASTER_KEY` supplied via Docker secret, not plain env var, in production
- [ ] `seedling rotate-key` is reachable only via a file-based CLI (`--old`/`--new`
      paths), never `BRIGID_MASTER_KEY`, for the reasons in §2.8 above

---

## 4. Automated Checks

### Required tooling

Install once before running the checks below (Rust ≥ 1.95 stable + nightly):

```bash
rustup toolchain install stable nightly
cargo install --locked cargo-audit cargo-deny cargo-llvm-cov cargo-cyclonedx
cargo +nightly install --locked cargo-fuzz
# System linker required by the workspaces' `.cargo/config.toml`:
sudo apt-get install -y mold
```

The brig·id devcontainer (`brig-id/roots/.devcontainer/`) provides all of the
above out of the box, plus `pnpm` and Playwright's browser binaries for the
`brig-id/app` checks below.

### Commands and working directories

Each command must be run from the listed repository checkout. Clone all
sibling repositories into the same parent directory (the layout the
`brig-id/roots` workspace expects); the reusable workflows in
`brig-id/.github` invoke the same commands from each repo's CI.

```bash
# In brig-id/crypto:
cargo audit                          # known CVEs
cargo deny check                     # license + supply chain
cargo clippy --all-targets --all-features -- -D warnings
cargo llvm-cov --summary-only        # crypto target: 100% (Phase 1)
cargo +nightly fuzz run fuzz_decrypt -- -max_total_time=60

# In brig-id/core (Cargo workspace under crates/):
cargo audit
cargo deny check
cargo clippy --all-targets --all-features -- -D warnings
cargo llvm-cov --workspace --summary-only   # workspace target: ≥ 95%
cargo +nightly fuzz run fuzz_parse_identifier -- -max_total_time=60   # fuzz/, separate [workspace]
cargo +nightly fuzz run fuzz_did_web_resolve -- -max_total_time=60
cargo +nightly fuzz run fuzz_jwt_validate -- -max_total_time=60

# In brig-id/server-seedling:
cargo audit
cargo deny check
cargo clippy --all-targets -- -D warnings
cargo cyclonedx                      # generate CycloneDX SBOM
cargo test --test rotate_key         # MASTER_KEY rotation round-trip over real HTTP + a software passkey

# In brig-id/app:
pnpm install --frozen-lockfile
pnpm audit                           # supply chain — check pnpm-workspace.yaml `overrides` if this fails
pnpm build                           # qwik check-client + static (SSG) build
pnpm test.e2e                        # Playwright suite — register/login/passkeys/sign-out against a real seedling
```

---

## 5. Coordinated Vulnerability Disclosure

See [`SECURITY.md`](./SECURITY.md) for the CVD process and contact details.
All security reports should be submitted via GitHub's private vulnerability reporting.
