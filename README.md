# qc-watchdog-relay-pub

This public repository stores only end-to-end encrypted Qianchuan watchdog access-token envelopes.

- Encryption: RSA-OAEP-SHA256 wrapping an AES-256-GCM data key.
- The decryption private key is DPAPI-protected on SUPER and is never uploaded.
- No refresh token, app secret, authorization code, or plaintext access token is stored here.
- A leaked envelope is unusable without the SUPER-local private key, and the embedded access token is short-lived.
