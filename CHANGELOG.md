<!-- markdownlint-disable MD024 -->

# Changelog

All notable changes to this project will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)

## Unreleased

### Added

- `Grumpkin::double_scalar_mul`, a joint `s1·P1 + s2·P2` with 256-bit scalars, and
  `Grumpkin::is_canonical_scalar` in `stellar-contract-utils`
  ([#983](https://github.com/OpenZeppelin/stellar-contracts/issues/983)).
- `bind_auditor` and `get_auditor` on the confidential auditor registry, the
  `KeyPossessionProof` type with `possession_challenge` and `verify_key_possession`, and
  `GENERATOR_H` in `stellar-confidential`
  ([#983](https://github.com/OpenZeppelin/stellar-contracts/issues/983)).

### Changed

- Breaking: the confidential auditor registry binds each `auditor_id` to the address of its
  auditor through `bind_auditor`, and `register_key` and `rotate_key` take a
  `KeyPossessionProof` instead of an `operator`: only the bound auditor can register or rotate
  the key, and only with a Schnorr proof that it knows the key's secret. The storage functions
  `register_key` and `rotate_key` no longer leave authorization to their caller: they call
  `require_auth` on the bound auditor, so a constructor or admin function that used them to
  set keys now needs that auditor's authorization and a proof. New errors `InvalidProof`
  (3304), `AuditorAlreadyBound` (3305) and `AuditorNotBound` (3306). Registered keys keep
  their storage layout; after upgrading a registry, call `bind_auditor` once for each id it
  already holds. Until then those keys keep serving `get_key` but cannot be rotated
  ([#983](https://github.com/OpenZeppelin/stellar-contracts/issues/983)).
- Bump `soroban-sdk` to 30.0.0 and `soroban-poseidon` to 30.0.0. Building contracts requires
  stellar-cli 30.0.0 or later. `stellar-confidential` is published separately from the other
  crates, once an `ultrahonk_soroban_verifier` release on soroban-sdk 30 is on crates.io
  ([#1021](https://github.com/OpenZeppelin/stellar-contracts/pull/1021)).
- Smart accounts: `do_check_auth` rejects a context after the first when none of its rule's signers is in the `AuthPayload`, so a rule that relies on its policies alone, such as a social recovery rule, authorizes only the root of the authorization entry. `social_recovery::enforce` also rejects a completion with an authenticated signer. A key can no longer retire an executable recovery attempt by declaring the completion as a sub-invocation that never runs ([#1025](https://github.com/OpenZeppelin/stellar-contracts/pull/1025)).
