# Madorin's web pages

The home, support, privacy and terms pages that the app and its Google Play listing link to, in the app's seven languages (English at the top, the others in a folder each). GitHub Pages builds them with Jekyll.

This folder is the source. It is published from the public repository `madorin-site`, because the app's own repository is private. After a change, copy the folder's contents to that repository's `main` branch.

- The contact address is `email` in `_config.yml`.
- The English pages are the authoritative ones; the others say so.
- Languages are listed in `_data/languages.yml`.
- The addresses are fixed in `lib/core/outside/app_links.dart` and `android/app/src/main/res/values*/links.xml`. Change them together.
- When the app reads, stores or sends something new, update the privacy page in every language, its date, and the data safety form in Play Console.
