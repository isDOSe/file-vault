<div align="center">

<img src=".github/assets/logo.png" alt="isDOSe logo" width="150">

# File Vault

**Encrypt and decrypt files of any size in Laravel — using streams, chunk by chunk.**

[![Latest Version on Packagist](https://img.shields.io/packagist/v/isdose/file-vault.svg?style=flat-square)](https://packagist.org/packages/isdose/file-vault)
[![Total Downloads](https://img.shields.io/packagist/dt/isdose/file-vault.svg?style=flat-square)](https://packagist.org/packages/isdose/file-vault)
[![Tests](https://img.shields.io/github/actions/workflow/status/isDOSe/file-vault/run-tests.yml?branch=master&label=tests&style=flat-square)](https://github.com/isDOSe/file-vault/actions/workflows/run-tests.yml)
[![License](https://img.shields.io/badge/license-MIT-brightgreen.svg?style=flat-square)](LICENSE.md)

Supported Laravel versions: **12 · 13** &nbsp;·&nbsp; PHP **8.2+**

<img src=".github/assets/file-vault.webp" alt="File Vault — streaming AES-256-CBC file encryption for Laravel" width="680">

</div>

---

> ### Actively maintained
> This package was originally created by [Costin Soare](https://github.com/soarecostin) and later continued by [Brainstud](https://github.com/brainstudnl), but both upstream repositories have been abandoned for a long time. This fork is **actively maintained by [isDOSe](https://github.com/isDOSe)**, with ongoing support for current Laravel versions (Laravel 10 → 13 so far) and regular dependency and test updates.

## About

File Vault lets you encrypt and decrypt files of **any size** in your Laravel application without loading them fully into memory. It reads and writes in chunks using PHP streams and [CBC encryption](https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation#Cipher_Block_Chaining_(CBC)), so large files are safe to process even on modest servers.

It uses Laravel's `Storage` layer under the hood, so it works with any storage disk you've configured — including the `local` disk and `s3`.

## Features

- Encrypt / decrypt files of any size using streams (never loads the whole file into memory)
- Works with Laravel Storage disks (`local`, `s3`, and any disk exposing paths)
- Encrypt or decrypt **in place** (source deleted) or as a **copy** (source preserved)
- Stream decrypted content directly to the browser for downloads
- Per-file encryption keys and key generation
- Configurable cipher: `AES-128-CBC` (default in encrypter) or `AES-256-CBC` (default in config)
- Supports `base64:`-prefixed keys
- Auto-discovery for Laravel (service provider and `FileVault` facade)
- Tested on Ubuntu and Windows against Laravel 12 and 13

## Requirements

| Requirement | Version |
| --- | --- |
| PHP | `^8.2` |
| Laravel (`illuminate/support`) | `^12.0 \|\| ^13.0` |
| PHP extension | `ext-openssl` |

## Installation

Install via Composer:

```bash
composer require isdose/file-vault
```

Laravel auto-discovers the service provider and registers the `FileVault` facade, so no manual registration is needed.

## Configuration

You can publish the config file to change the default disk, key or cipher:

```bash
php artisan vendor:publish --provider="Brainstud\FileVault\FileVaultServiceProvider" --tag="file-vault-config"
```

This is the content of `config/file-vault.php`:

```php
return [
    /*
     * The default key used for all file encryption / decryption.
     * Looks for FILE_VAULT_KEY in your .env file; falls back to APP_KEY.
     */
    'key' => env('FILE_VAULT_KEY', env('APP_KEY')),

    /*
     * The cipher used for encryption.
     * Supported options: AES-128-CBC and AES-256-CBC.
     */
    'cipher' => 'AES-256-CBC',

    /*
     * The Storage disk used by default to locate your files.
     */
    'disk' => 'local',
];
```

> **Key length:** the key must be 16 bytes for `AES-128-CBC` and 32 bytes for `AES-256-CBC`. Keys starting with `base64:` are decoded before use, which is the easiest way to store binary keys in `.env`.

## Usage

The `FileVault` facade uses Laravel's `Storage`. All file paths you pass in are relative to the selected disk's root. By default the `local` disk from the config is used, but you can override it per call with `->disk()`.

### Encrypting a file

`encrypt` encrypts the source file and deletes it when done. With no destination name, the encrypted file is saved next to the original with an `.enc` suffix.

```php
FileVault::encrypt('file.txt');
// creates file.txt.enc and deletes file.txt
```

Choose a custom destination name:

```php
FileVault::encrypt('file.txt', 'encrypted.txt');
// creates encrypted.txt and deletes file.txt
```

Keep the original file with `encryptCopy`:

```php
FileVault::encryptCopy('file.txt');
// creates file.txt.enc, keeps file.txt

FileVault::encryptCopy('file.txt', 'encrypted.txt');
// creates encrypted.txt, keeps file.txt
```

Use a different disk:

```php
FileVault::disk('s3')->encrypt('file.txt');
```

Method signatures:

```php
public function encrypt(string $sourceFile, ?string $destFile = null, bool $deleteSource = true): static

public function encryptCopy(string $sourceFile, ?string $destFile = null): static
```

### Decrypting a file

`decrypt` decrypts the source file and deletes the encrypted file when done. If the source ends in `.enc`, the suffix is removed for the destination; otherwise `.dec` is appended.

```php
FileVault::decrypt('file.txt.enc');
// creates file.txt and deletes file.txt.enc

FileVault::decrypt('encrypted.txt');
// creates encrypted.txt.dec and deletes encrypted.txt
```

Choose a custom destination name:

```php
FileVault::decrypt('encrypted.txt', 'decrypted.txt');
// creates decrypted.txt and deletes encrypted.txt
```

Keep the encrypted file with `decryptCopy`:

```php
FileVault::decryptCopy('file.txt.enc');
// creates file.txt, keeps file.txt.enc

FileVault::decryptCopy('file.txt.enc', 'decrypted.txt');
// creates decrypted.txt, keeps file.txt.enc
```

Use a different disk:

```php
FileVault::disk('s3')->decrypt('file.txt.enc');
```

Method signatures:

```php
public function decrypt(string $sourceFile, ?string $destFile = null, bool $deleteSource = true): static

public function decryptCopy(string $sourceFile, ?string $destFile = null): static
```

### Streaming a decrypted file

`streamDecrypt` decrypts the file directly to `php://output`, so you can send a download without ever storing the decrypted file on disk. Combine it with Laravel's [`streamDownload`](https://laravel.com/docs/12.x/responses#file-downloads) response:

```php
return response()->streamDownload(function () {
    FileVault::streamDecrypt('file.txt.enc');
}, 'original-name.txt');
```

### Using a different key per file

Override the key for a single operation:

```php
FileVault::key($encryptionKey)->encrypt('file.txt');
FileVault::key($encryptionKey)->decrypt('file.txt.enc');
```

Generate a key with the right length for the configured cipher:

```php
$encryptionKey = FileVault::generateKey();
```

### API reference

| Method | Description |
| --- | --- |
| `disk(string $disk)` | Select the Storage disk for this call |
| `key(string $key)` | Use a custom encryption key for this call |
| `encrypt($source, $dest = null, $deleteSource = true)` | Encrypt a file; default destination is `$source.enc` |
| `encryptCopy($source, $dest = null)` | Encrypt a file and keep the source |
| `decrypt($source, $dest = null, $deleteSource = true)` | Decrypt a file; removes `.enc` or appends `.dec` |
| `decryptCopy($source, $dest = null)` | Decrypt a file and keep the encrypted source |
| `streamDecrypt($source)` | Decrypt directly to `php://output` |
| `generateKey()` | Generate a random key sized for the configured cipher |

### Laravel tutorials

The original author wrote a two-part tutorial series on encrypting large files in Laravel:

- [Part 1 — How to encrypt large files in Laravel](https://medium.com/swlh/how-to-encrypt-large-files-in-laravel-293460836ded?source=friends_link&sk=976ab6e5d1cfb52e10c801fe0cb04fca)
- [Part 2 — How to encrypt & upload large files to Amazon S3 in Laravel](https://medium.com/@soarecostin/how-to-encrypt-upload-large-files-to-amazon-s3-in-laravel-af88324a9aa?sk=a9a358a3892e898a60448d5314fb3dc0)

> These tutorials were written for earlier versions; the API is the same, but check the requirements above for current Laravel support.

## Testing

Run the test suite with:

```bash
composer test
```

## Roadmap

Ideas for improvements that may land **some day** — no promises, no dates, just a wishlist. Contributions are welcome.

- [ ] **Authenticated encryption (AEAD)** — optional AES-256-GCM (or encrypt-then-MAC) mode to detect tampering, while keeping backwards compatibility with CBC files
- [ ] **Configurable chunk size** — expose the block size instead of the hardcoded 255-block chunks
- [ ] **Key rotation helper** — re-encrypt existing files from an old key to a new key in place or to a new disk
- [ ] **Streaming encryption response helper** — `streamEncrypt` / upload encrypted streams without a temp file
- [ ] **Adapter-agnostic streaming** — drop the S3-specific path/stream-wrapper handling in favor of Laravel/Flysystem streams
- [ ] **Artisan commands** — `file-vault:encrypt`, `file-vault:decrypt` and `file-vault:key` for one-off CLI operations
- [ ] **Progress callback** — report bytes processed so long-running operations can show progress
- [ ] **Expanded tests** — wrong key, corrupted/tampered files, empty files, huge files, and S3 fake disk coverage
- [ ] **Static analysis** — add PHPStan/Larastan at a high level to CI
- [ ] **PHP 8.4 / 8.5 CI** — widen the test matrix as new PHP versions are released
- [ ] **Full encrypted stream encryption** — encrypt from an arbitrary input stream, not only a path on disk

## Changelog

See [CHANGELOG](CHANGELOG.md) for recent changes.

## Contributing

Contributions are welcome. See [CONTRIBUTING](CONTRIBUTING.md) for guidelines.

## Security

If you discover a security issue, please report it privately via [GitHub Security Advisories](https://github.com/isDOSe/file-vault/security/advisories/new) instead of opening a public issue.

## Credits

- **Maintained by** [Ernesto Flames / isDOSe](https://github.com/isDOSe)
- Originally created by [Costin Soare](https://github.com/soarecostin)
- Continued by [Brainstud](https://github.com/brainstudnl)
- Built on [Laravel Package Boilerplate](https://laravelpackageboilerplate.com)

## License

The MIT License (MIT). See [LICENSE.md](LICENSE.md) for details. Original work copyright (c) Costin Soare.
