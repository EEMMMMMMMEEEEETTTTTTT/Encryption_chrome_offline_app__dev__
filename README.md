# Veil — private file encryption

Veil is a standalone browser app for encrypting and decrypting files locally. It supports any file type and keeps the original filename and MIME type encrypted in the file data, so decryption restores the original name and type.

Live website: https://eemmmmmmmeeeeettttttt.github.io/Encryption_chrome_offline_app__dev__/

## Run and install in Chrome

To preview it locally, run a static web server from this folder:

```sh
python3 -m http.server 8080
```

Open `http://localhost:8080` in Chrome. For a live website, publish these files to any static web host with HTTPS. Chrome only allows PWA installation and service workers on HTTPS or localhost; opening `index.html` directly still works for file encryption but does not enable installation.

Click the prominent **Install Veil in Chrome** button (or use Chrome's **Install Veil** menu item). Open the installed app once while online. The service worker caches the app shell and serves it cache-first, so the installed Chrome app can open without contacting the website; no separate HTML file is needed.

Choose **Encrypt files** or **Decrypt files**, add one or more files, and enter a custom passphrase if you want one. Leave the field blank to use the shared default `veil-public-default-v1`; if you enter a custom passphrase, you must remember it to decrypt those files. The built-in default is visible in the public app source, so it is not secret and must not be used for sensitive files. It can be changed by editing `DEFAULT_PASSPHRASE` in `index.html`; changing it makes files encrypted with the previous default impossible to decrypt with the new version unless you restore the old value.

To unlock files, choose **Unlock / decrypt**, select a `.encrypted` file made by Veil, and use the same passphrase that encrypted it. Use **Preview** on decrypted images, audio, video, and text to view them in Veil without downloading first. Browser support depends on the media format; other file types can still be downloaded from the result row. Files encrypted by other applications require that application's format and key, and are not compatible with Veil. For custom encryption, confirm your passphrase before starting.

Encrypted files are saved with the `.encrypted` suffix. Keep the encrypted file and remember the passphrase: Veil does not store or recover passphrases. Encryption and decryption happen in the browser; files are not uploaded.

## Encryption format

Veil derives a 256-bit AES-GCM key from the passphrase using PBKDF2-HMAC-SHA-256 (310,000 iterations) and a fresh random 16-byte salt for each file. AES-GCM uses a fresh 12-byte nonce and authenticates the version and salt. The encrypted payload includes the original filename, MIME type, and file bytes.

This is a simple static app with no build step or external dependencies. Modern browser Web Crypto support is required.
