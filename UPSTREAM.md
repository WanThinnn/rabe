# Vendored RABE backend

Source: https://github.com/WanThinnn/rabe.git

Pinned commit: cc38780560125f344d74c92cc973d829d60dfd8f

Upstream authors and MIT terms are retained in LICENSE and source files.
SDK integration patch: optional per-scheme Cargo features; the SDK bridge
enables only serde and ac17-cp. Default builds retain all schemes.
The SDK-owned C ABI lives in bindings/ffi/rabe, outside this vendor.
Local AC17/AES integration also borrows plaintext/ciphertext slices, constructs
AES-GCM output without prefix insertion, clears owned secret key/scalar/KDF
storage on drop, enables AES key-schedule zeroization and propagates MSP errors.
These changes preserve existing JSON and nonce/ciphertext/tag representations.
