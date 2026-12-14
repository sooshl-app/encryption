# Sooshl: Description of the end-to-end encryption

Version: 14 December 2026. Protocol identifier: `sooshl-e2e-v1`.
Provider: Brachmann & Mente GbR, Zur Saaleaue 93, 06122 Halle (Saale), Germany, kontakt@sooshl.app

## Purpose

Sooshl is a free social app for adults to find local events, activities and groups. Private messages between members (text,
images, files and voice messages) are end-to-end encrypted. Only the devices of the participants can decrypt them. Chats in
rooms, posts and all other content are not end-to-end encrypted; they are protected in transit by TLS. Encryption is fixed and
cannot be changed or replaced by users. The app offers no programming interface for cryptography.

## Algorithms

Only published, internationally standardised algorithms are used:

| Function | Algorithm | Standard |
|---|---|---|
| Content encryption | AES-256 in GCM mode, 96-bit IV, 128-bit tag | FIPS 197, NIST SP 800-38D |
| Key agreement | ECDH on curve P-256 | NIST SP 800-56A, SP 800-186 |
| Signatures | ECDSA on curve P-256 with SHA-256 | FIPS 186-5 |
| Key derivation | HKDF with SHA-256 | RFC 5869 |
| Password-based key derivation | PBKDF2 with HMAC-SHA-256, 310,000 iterations, 128-bit salt | RFC 8018 |
| Hash | SHA-256 | FIPS 180-4 |

Implementation: the open-source libraries `@noble/ciphers`, `@noble/curves` and `@noble/hashes` (MIT licence). Random numbers
come from the operating system.

## Protocol

1. **Identity keys.** Each member has a P-256 key pair per identity version. The private key is created on the device. Public
   keys are encoded as JWK (`kty` EC, `crv` P-256).
2. **Message encryption.** Each message is a UTF-8 JSON object encrypted with a content key using AES-256-GCM. The additional
   authenticated data is `sooshl-e2e-v1/message/<conversation id>`. The stored form is base64(IV ‖ ciphertext ‖ tag).
3. **Key envelopes.** The random 256-bit content key is encrypted separately for each recipient identity version. The sender
   creates an ephemeral P-256 key pair, computes the ECDH secret (x-coordinate, 32 bytes) with the recipient's public key and
   derives a 256-bit key with HKDF-SHA-256 (salt `sooshl-e2e-v1`, info `sooshl-e2e-v1/envelope/<profile id>:<version>`). This
   key encrypts the content key with AES-256-GCM. The envelope contains the ephemeral public key and the sealed content key.
4. **Sender signature.** The sender signs the SHA-256 hash of a canonical JSON array (protocol identifier, the word `sign`,
   conversation id, sender profile, sender version, text, attachment data, video link) with ECDSA P-256 (compact r ‖ s, low-S).
5. **Attachments.** Files are encrypted with the content key and their own random IV using AES-256-GCM. The additional
   authenticated data is `sooshl-e2e-v1/attachment/<path>`.
6. **Safety number.** For each of the two partners, SHA-256 is computed over `sooshl-e2e-v1/safety-number`, the profile id, a
   zero byte and the public key point. Each hash yields 30 decimal digits; both halves are sorted by profile id and shown as 60
   digits in groups of five. Members can compare them to verify each other.
7. **Transfer to a new device.** The key bundle is encrypted to the public key of the new device in the same way as an
   envelope, with purpose `transfer` and the device id as context.
8. **Backup.** The key bundle is encrypted with a random 256-bit backup key. The backup key is encrypted with a key derived by
   PBKDF2 from a 24-character recovery code that only the member knows. The provider cannot open the backup.

The provider stores encrypted messages, envelopes, public keys and encrypted backups. It has no access to private keys in
readable form or to the recovery code.
