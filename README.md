# Vigenere Cipher Security Lab

## Project summary
An educational web application that implements the classical Vigenere cipher and explains its algorithm, attacks, countermeasures, historical/educational applications, and limitations.

## Files
- `index.html` — complete responsive application. HTML, CSS and JavaScript are included in one file.

## Run locally
1. Download and extract the ZIP.
2. Open `index.html` in a modern browser.
3. Enter a message and an alphabetic key.
4. Encrypt, then copy the ciphertext into the decryption panel with the same key.

No server, database, API key, or build process is required.

## Deploy using GitHub Pages
1. Sign in to GitHub and create a new public repository, for example `vigenere-cipher-project`.
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish. The live URL will look like:
   `https://YOUR-USERNAME.github.io/vigenere-cipher-project/`
7. Open the URL in a private/incognito window to verify it works.

## Algorithm
Map A–Z to 0–25. For each alphabetic plaintext character P and repeating key character K:
- Encryption: C = (P + K) mod 26
- Decryption: P = (C - K + 26) mod 26

The app advances the key only when it processes an A–Z letter. Spaces, punctuation and digits are preserved.

## Test vector
Plaintext: `ATTACKATDAWN`
Key: `LEMON`
Repeated key: `LEMONLEMONLE`
Expected ciphertext: `LXFOPVEFRNHR`
Decrypting the expected ciphertext with key `LEMON` should return `ATTACKATDAWN`.

## Important security note
This is a classroom demonstration. Repeating-key Vigenere is not secure for modern confidentiality. Use vetted authenticated encryption (for example AES-GCM) through a trusted cryptographic library for real systems.
