# More to check: authentication, authorization, business rules, and cryptography

Detailed checks for the `More to check` classes in ATTACK-CLASSES.md. Open when the target has identity, authorization, payments/entitlements, or cryptography in scope. Each check states the required property; `Signals:` lists grep terms that locate the code.

**More to check: Authentication and identity** (subagent_type: `general`)
- **Canonical identifiers**: Identifier comparison must use one canonical case and Unicode form at registration, lookup, and cache key.
  Signals: casefold, normaliz, nfkc, unicode, lowercase

**More to check: Authorization and isolation of data** (subagent_type: `general`)
- **Property-level read exposure**: Response serializers, projections, include/expand/field-selection parameters, GraphQL selection sets, and computed fields, on list, detail, search, error, and legacy responses, alternate formats and API versions, emails, and webhook payloads: output must be built from an explicit field allowlist authorized for the recipient's role, the operation, and the object state, applied after field names and aliases resolve — never from the whole hydrated model or a related object holding a protected property. An object-level check does not authorize every field of that object. Compare sibling serializers of the same record for extra fields.
  Signals: serializer, resolver, projection, expand, fields, select_related, graphql, to_json, response, webhook, payload
- **Property-level write allowlist**: Request binders, patch handlers, ORM bulk updates, nested attributes, and import rows: a server-side allowlist of writable properties for each role must apply. Aliases, old field names, and embedded objects must reach the same property decision as the canonical field.
  Signals: permit, fillable, guarded, mass_assign, nested_attributes, patch

**More to check: Business rules and abuse of value** (subagent_type: `general`)
- **Server recomputation of price and quote at commit**: Order, invoice, and transfer commit code: amounts, quantities, tax, shipping, and currency must be recomputed on the server from trusted item identifiers and one stored quote version, with checked decimal arithmetic, sign and maximum bounds, merged duplicate lines, and repricing when destination, currency, or exemption changes.
  Signals: price, quote, amount, tax, currency, checkout
- **Payment event binding and balanced lifecycle**: Payment provider callbacks and refund, dispute, and payout handlers: each event must be authenticated, deduplicated, and matched to one transaction by reference, amount, and currency; lifecycle state must only move forward; cumulative refunds and credits must never exceed the captured amount.
  Signals: payment, refund, dispute, payout, chargeback
- **Atomic benefit redemption**: Coupon, voucher, gift-card, reward, and credit redemption code: the eligibility check and the consumption must be one atomic write bound to principal, transaction, stacking group, expiry, and lifetime cap; refund or cancellation of the qualifying transaction must reverse the benefit.
  Signals: coupon, voucher, gift, reward, redeem, promo
- **Approval bound to the executed operation**: Approval, consent, and multi-party sign-off records in ordinary workflows: the executor must act on an immutable digest of requester, subject, resource, action, amount, scope, and version as rendered to the approver, reject later edits, reject the requester as approver, and consume the approval once.
  Signals: approv, sign_off, consent, requester
- **Outbound message limits and consent**: Handlers where a lower-trust action sends email, SMS, push, invitations, or notifications: a cumulative limit keyed on canonical actor, recipient, and template must apply before enqueue on every equivalent route, recipient consent or verification must be checked, and deliveries per trigger must be bounded.
  Signals: sms, email, sendmail, send_mail, notification, invit
- **Server-side challenge and risk-decision verification**: Challenge, bot-check, and risk-decision verification: the proof must be verified on the server before the protected effect, bound to the expected action, hostname, and actor, accepted once and only while fresh, and a verifier error or timeout must deny, on every route to that effect.
  Signals: captcha, turnstile, siteverify, challenge, risk_score
- **Aggregate bounds on bulk reads**: List, search, export, and profile routes: page size and total reach must be capped on the server, every representation of a record must return the same minimized fields, and cumulative reads must be counted per canonical actor across equivalent routes, not per route or per request.
  Signals: page_size, per_page, max_results, bulk, pagination
- **Domain-format validators that gate a decision**: Checksum, card, account, postal-code, phone, and ID validators that gate a payment, identity, authorization, or sink decision: each must follow the published format, with its length bounds, separators, and digit set, and accept only valid values. A defect counts only when it gates a boundary or affects a principal.
  Signals: checksum, luhn, iban, postal, postcode, phone

**More to check: Cryptography, secrets, and certificates** (subagent_type: `general`)
- **Password verifier storage**: Password verifier creation, login verification, and migration code: each must call a dedicated password-hashing function with a unique random salt, store algorithm and cost parameters at current work and memory settings, rehash on login, and keep no fast-digest or legacy verifier as fallback.
  Signals: password, bcrypt, argon2, scrypt, pbkdf2, md5
- **Cryptographic context binding**: Every encryption, decryption, signing, and verification call: associated data or a domain-separation label must bind key version, tenant, recipient set, purpose, and protocol, with envelope metadata authenticated, so the receiver rejects a valid object moved to another context or key-identifier scope.
  Signals: aad, associated_data, encrypt, decrypt, envelope, key_id
- **Uniform cryptographic failure and compression**: Decrypt and verify failure handlers, and any compression before encryption: the tag check must precede padding removal, parsing, or decompression; all failure causes must give one identical status, body, and connection behavior; secrets must not be compressed together with lower-trust input.
  Signals: decrypt, padding, mac, compress, gzip
- **Algorithm and parameter allowlist**: Every algorithm, mode, padding, key-size, and tag-length argument, including provider defaults and alias strings: each must resolve through one allowlist that excludes obsolete digests and ciphers, short keys, legacy padding, and truncated tags; no peer, header, or stored record may select outside it.
  Signals: algorithm, cipher, sha1, md5, ecb
- **Effective entropy of generated values**: Token, code, and key generation through to the final stored or sent string: the value must come from the system generator with no caller-managed seed, keep enough bits after truncation and encoding for its lifetime and attempt limit, and avoid modulo bias and generator state copied across fork.
  Signals: random, uuid, nonce, seed, entropy
- **Verified object is the consumed object**: Code that runs after signature verification on any signed format: the consumer must use the exact bytes or typed object the verifier returned, with no second parse, reserialization, or separate fetch of detached content, and the parser must reject duplicate keys and non-canonical encodings.
  Signals: verify, signature, jws, canonical, reserializ
- **In-repo primitive implementations**: In-repo or vendored implementations of ciphers, curves, big-number arithmetic, and signature math: they must validate points and parameters, contain no branch, table index, or early exit that depends on secret data, and pass published test vectors; otherwise require a maintained, version-pinned provider.
  Signals: curve, bigint, montgomery, scalar, ecdsa, ed25519
