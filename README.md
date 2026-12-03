# BlockBunker_Umbrel

![BlockBunker vault setup screen (demo recovery key)](docs/vault-setup.png)

BlockBunker for Umbrel is a self-hosted, local-first personal finance and crypto portfolio tracker running directly on your home server. By deploying it on Umbrel, you eliminate reliance on third-party cloud dashboards—keeping your wallet addresses, balances, and transaction history completely private on your own hardware.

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

## ⚠️ Security note

The master password locks the BlockBunker screen, but the vault data itself is saved **unencrypted** in your browser's local storage. Anyone with access to that browser profile, or a malicious browser extension, could read it.

- Open BlockBunker only from a computer and browser profile you trust, with no untrusted extensions.
- Keep real-money seed phrases backed up offline too (on paper or metal), not only here.
- To leave nothing behind in a browser, turn off auto-save and use JSON export and import instead.

## License

MIT. See [LICENSE](LICENSE).
