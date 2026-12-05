# BlockBunker for Umbrel

![BlockBunker vault setup screen (demo recovery key)](docs/vault-setup.png)

BlockBunker for Umbrel runs the BlockBunker crypto vault on your own Umbrel home server. It keeps track of wallet seed phrases, public addresses and mining rig logins, with no outside servers or accounts. You open it from any browser on your home network, and nothing is uploaded anywhere.

**Current version: 1.2.0**
- Your vault is encrypted with AES-256 and auto-locks after 10 idle minutes.
- Scan address QR codes from a photo or screenshot.
- Keep several coin addresses on one wallet, with an optional seed phrase for card wallets like Tangem.
- Make encrypted backups that open on any computer with your master password.

## Install on Umbrel

BlockBunker installs from the **CryptoPounder** community app store.

1. On your Umbrel, open the **App Store**.
2. Click the **⋯** menu (top-right) and choose **Community App Stores**.
3. Paste this address and click **Add**:
   ```
   https://github.com/Pnipper/BlockBunker
   ```
4. Open the **CryptoPounder** store, find **BlockBunker** and click **Install**.

Updates show up in the same store. When one is available, click **Update** on the app.

**Updating from 1.0:** in your current vault click **Export .JSON** first to keep a backup. After the update, unlock with your usual password. Your vault upgrades to encryption automatically, and asks for your security answer once so answer recovery keeps working.

## Security

Everything you save is encrypted in your browser (AES-256 with an HMAC check; keys from your master password via PBKDF2-SHA256 at 600,000 rounds). Your Umbrel only serves the page: your vault data never reaches the server, and the page is blocked from contacting any outside server.

Things to know on Umbrel:
- **Your data lives in the browser you use,** not on the Umbrel. Opening BlockBunker from another computer shows an empty vault; use **Export Encrypted Backup** and **Import Backup** to move it.
- **Umbrel serves apps over plain http,** so someone already on your home network could swap in a fake page. Use it only on a network you trust.
- **No camera on http:** browsers only allow webcams on secure pages, so use **Use a Picture Instead** to scan QR codes.
- Use a browser profile with no untrusted extensions, pick a long master password, and keep real-money seed phrases backed up offline too (paper or metal).

## License

MIT. See [LICENSE](LICENSE).
