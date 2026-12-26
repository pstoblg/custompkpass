# Custom pkpass

Design Apple Wallet passes in the browser and export them as signed `.pkpass` files. Add photos, text and emoji, drag and pinch them into place, fill in fields and a QR code, then export.

Everything runs on your device. There is no server, and the page is blocked from sending data anywhere.

## Put it online

1. Upload `index.html` and `README.md` to this repository.
2. Open **Settings > Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
3. After a minute or two the app is at `https://<username>.github.io/<repository>/`.

## Signing

iPhones only open passes signed with an Apple Pass Type ID certificate, which needs a paid Apple Developer membership. Press **Export** and follow the steps shown. You do this once.

1. Create a key in the app. You get a request file.
2. At Apple Developer, register a Pass Type ID, create a Pass Type ID Certificate with the request file, and download `pass.cer`.
3. Download Apple's Worldwide Developer Relations intermediate certificate.
4. Add both files in the app.

**Without a certificate** you can still save the pass. It downloads as `.txt`, which you rename to `.pkpass` in the Files app. Apple Wallet won't open it, because it isn't signed.

Download the signing backup and keep it private. **Never upload the backup, a `.pem` file or a key to this repository.** The key is stored in your browser for the whole `<username>.github.io` address, so only host pages you trust there.

## Pass styles

| Style | Picture area |
| --- | --- |
| Poster | Whole pass, iOS 27 and later. Older iPhones get a generic card. |
| Store card, Coupon | Wide banner |
| Event ticket | Slim banner |
| Generic card | Small square |
| Boarding pass | None |

The preview is close to Wallet but not identical. Check the finished pass on an iPhone.

QR preview code by Kazuhiko Arase, MIT licence.
