# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.3.2] - 2026-12-22

### Fixed

- **Large downloads failed whole when the connection dropped midway.** `downloadAndDecrypt` and `downloadAndDecryptStream` now pick the download up again with a `Range` request from the first byte not yet received, up to 3 times, so a short network break no longer throws `DOWNLOAD_FAILED`. A resume is used only when the response had a Content-Length and the server answers `206` for exactly the rest of a file of that size; otherwise the original error is kept as `cause`, as before. A single `Range: bytes=N-` is a CORS-safelisted request header in current Chrome, Firefox (117+) and Safari, so cross-origin servers need no extra CORS rule for it; older browsers send a preflight, and if the server does not allow `Range` the original error is kept. When the server exposes `Content-Range`, the resumed range is checked against it; otherwise against `Content-Length`.

## [1.3.1] - 2026-10-15

### Fixed

- **Long downloads could lose their file while it was being saved.** The temporary-file sweep (run before each disk-backed download and by `cleanupDownloadCache`) judged a file's age by its creation time, so a download that took longer than 30 minutes was removed by the next sweep right after it was handed to the browser — for example when another download started or another tab called `cleanupDownloadCache` — and the save failed with `NotFoundError`. Reproduced in WebKit 26 and Chromium 143.
  - Each temporary file is now protected by a Web Lock held by the page that created it, from creation until its own removal; sweeps skip locked files. When that page closes, the lock is released and its files become eligible.
  - A file's age is now measured from its last write (`File#lastModified`, updated when the download completes), so files are protected for 30 minutes after saving even where Web Locks are unavailable.
- `cleanupDownloadCache(maxAgeMs)` now means: remove files last written at least `maxAgeMs` ago that no open page is using.

## [1.3.0] - 2026-10-14

### Added

- **Disk-backed downloads** - `downloadAndDecrypt` and `downloadAndDecryptStream` assemble streaming-encrypted files in a temporary Origin Private File System file instead of an in-memory Blob, and save that disk-backed `File`. WebKit keeps `Response#blob()` results in memory: decrypting a 1GB file at 80MB/s peaked at ~4.9GB renderer memory in-memory vs ~350MB disk-backed (Playwright WebKit 26). Writes use `createWritable()` where available and a `createSyncAccessHandle()` worker on Safari 15.2-18.
- `storage: 'auto' | 'memory'` option (default `'auto'`). `'auto'` falls back to memory when OPFS is unavailable, the quota estimate is too small, or a worker cannot be started; a `QuotaExceededError` mid-download restarts the download once in memory.
- `cleanupDownloadCache(maxAgeMs?)` removes temporary download files left by closed tabs. Temporary files are otherwise removed 30 minutes after saving, and stale ones before each disk-backed download.
- `DownloadStorage` type.

### Changed

- Bundle size is now ~6.6KB minified + gzipped (was ~4.9KB); the README claim is updated to < 7KB. Apps that do not use the download functions tree-shake the disk code away (`sideEffects: false`). CI now checks the minified + gzipped ES build against 7KB instead of the unminified file against 20KB.

## [1.2.0] - 2026-10-14

### Changed

- **`downloadAndDecrypt` streams streaming-encrypted files** - The response body is decrypted while it downloads instead of being buffered whole, so large files no longer hold the full ciphertext (plus a combined copy) in memory. Single-shot files are buffered once into a pre-sized buffer.
- **`downloadAndDecryptStream` decrypts the response body directly** instead of reading it into a Blob first.
- Download progress is emitted once per percentage point instead of once per network chunk, and only moves forward. Streaming-encrypted downloads report `downloading` 0-95% (decryption runs in parallel), then `complete`.
- The saved file's object URL is revoked after 40 seconds instead of immediately after `click()`, which could cancel large saves in Safari and Firefox.
- Streaming decryption no longer re-copies the remaining buffer once per encrypted chunk when a network read contains many chunks.

### Added

- `CryptoError` accepts `{ cause }` and keeps the original failure. `DOWNLOAD_FAILED`, `DECRYPTION_FAILED` and `ENCRYPTION_FAILED` raised for unexpected errors (network drops, stream errors, memory allocation failures) now carry the original error as `error.cause`.

### Fixed

- Wrong password/keyfile on a streaming-encrypted file now reports `INVALID_PASSWORD` / `INVALID_KEYFILE` in browsers. Chromium rejects `Response#blob()` with a generic `TypeError` when the source stream errors, which previously surfaced as `DECRYPTION_FAILED` (`decryptFile`) or `DOWNLOAD_FAILED` (`downloadAndDecryptStream`).

## [1.1.2] - 2026-01-02

### Fixed

- Fixed TypeScript strict mode errors with missing return types on callbacks
- Removed unnecessary type assertions flagged by ESLint
- Fixed `async flush()` method without `await` expression in `createDecryptStream`

## [1.1.1] - 2026-01-02

### Added

- **`encryptFileAuto`** - Hybrid encryption that automatically switches to streaming for large files
  - Configurable size threshold (default: 100MB)
  - Same API as `encryptFile` with additional options
- **`downloadAndDecryptStream`** - Streaming version of `downloadAndDecrypt` for large files
- **Auto-detection in `decryptFile`** - Now automatically handles streaming-encrypted files
  - No need to check format and call separate functions
  - Seamlessly delegates to streaming decryption when needed
- New types: `AutoEncryptOptions`, `DownloadDecryptStreamOptions`

### Changed

- **StreamProgressPhase unified** - Now uses `'encrypting'` / `'decrypting'` instead of `'processing'`
  - Aligns with non-streaming `Progress` phases for UI compatibility
  - Easier to share progress UI components between streaming and non-streaming modes

### Fixed

- `decryptFile` no longer throws `UNSUPPORTED_FORMAT` for streaming-encrypted files

## [1.1.0] - 2026-01-02

### Added

- **Streaming Encryption/Decryption** for memory-efficient large file handling
  - `encryptFileStream` - Stream-based file encryption
  - `decryptFileStream` - Stream-based file decryption
  - `createEncryptStream` - Low-level encryption TransformStream
  - `createDecryptStream` - Low-level decryption TransformStream
  - `isStreamingEncryption` - Check if encryption type is streaming format
- New encryption markers for streaming format (`0x11`, `0x12`)
- Chunk-based processing with configurable chunk size (default: 64KB)
- Independent authentication per chunk for streaming integrity
- New types: `StreamEncryptOptions`, `StreamDecryptOptions`, `StreamProgress`
- Constants: `DEFAULT_CHUNK_SIZE`, `STREAM_FORMAT_VERSION`

### Changed

- `getEncryptionType` now returns `'password-stream'` or `'keyfile-stream'` for streaming-encrypted files
- `isEncryptedFile` now recognizes streaming format markers
- `EncryptionType` extended with streaming types

## [1.0.0] - 2025-01-01

### Added

- Initial release
- `encryptFile` - AES-256-GCM file encryption with password or keyfile
- `decryptFile` - File decryption with automatic type detection
- `generateKeyFile` - 256-bit random key generation
- `parseKeyFile` - Keyfile JSON parsing with validation
- `downloadKeyFile` - Browser download helper for keyfiles
- `computeKeyFileHash` - SHA-256 hash for server-side verification
- `getEncryptionType` - Detect encryption method (password/keyfile)
- `isEncryptedFile` - Check if file is encrypted
- `generateRandomPassword` - Cryptographically secure password generation
- `downloadAndDecrypt` - Download from URL + decrypt + save
- `CryptoError` - Typed error class with error codes
- Progress callbacks for all async operations
- Full TypeScript support with exported types
- Zero dependencies - uses only Web Crypto API
