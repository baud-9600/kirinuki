<img src="screenshots/icon-512.png" width="96" alt="">

# Feeds

A reader for feeds, podcasts, Gemini, gopher and Spartan: text only, kept on the phone. For the [Mudita Kompakt](https://mudita.com/products/kompakt/) and other E Ink devices with Android 12 or later.

| | | | |
|---|---|---|---|
| ![The feeds](screenshots/1-feeds.png) | ![Articles](screenshots/2-articles.png) | ![An article](screenshots/3-article.png) | ![A capsule over Gemini](screenshots/4-capsule.png) |

## Features

- **Read offline:** feeds are fetched on Wi-Fi and stored, so reading needs no connection.
- **Text only:** no images and no web view; volume keys and swipes turn the page.
- **Read aloud:** the phone's own voice reads an article, underlining each sentence.
- **Podcasts:** play with the screen off, keep your place, set a sleep timer, download episodes.
- **Small web:** open Gemini, gopher and Spartan links, and subscribe to gemlogs.
- **Save a page:** share a link to Feeds and keep the whole article.
- **Easy moves:** OPML in and out, and QR codes both ways.

Everything it does, in detail: [the guide](docs/GUIDE.md).

## Good to know

- Most feeds carry only a summary. Fetching the full text can fail, and the app then says so and shows the summary.
- On a Kompakt, switch Feeds on in DuraSpeed, or feeds are not refreshed in the background. [How to](docs/GUIDE.md#on-a-mudita-kompakt).

## Install

Download [kirinuki.apk](https://github.com/wanderwildwood/kirinuki/releases/latest/download/kirinuki.apk) and open it on the phone. For updates, use [InkWell](https://github.com/kongeskog/inkwell) or [Obtainium](https://github.com/ImranR98/Obtainium). In Obtainium, choose `kirinuki.apk`.

## Privacy

No account with the developer, no ads and no tracking. The app contacts the feeds, podcasts, pages and capsules you add, and a feed server only if you sign in to one. The full list is in the [privacy policy](PRIVACY.md).

## Building

```
./gradlew assembleRelease
```

Without a signing key of your own in `signing/`, the APK comes out unsigned.

## Credits and license

A fork of [Feeder](https://github.com/spacecowboy/Feeder) by [Jonas Kalderstam](https://github.com/spacecowboy) (GPL-3.0), pared to a reader. Full-text extraction by [Readability4J](https://github.com/dankito/Readability4J), interface with Mudita's [MMD](https://github.com/mudita/MMD).

[GPL-3.0](LICENSE), the same as Feeder. Questions and ideas: [Discord](https://discord.gg/UMW8yJg7dQ).
