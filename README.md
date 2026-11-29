# PokeCatch IPA (unofficial shell)

A minimal fullscreen WKWebView shell for the Poke'Catch web game
(https://pokecatch-online.app/), built into an **unsigned IPA** by GitHub
Actions on every push. Sign it with your own certificate and install it.

- Loads the live game (internet required, it is an online game).
- Persistent cookies / localStorage: saves and sign-in survive relaunch.
- The game icon is fetched from the site during the build.
- Bundle ID: `app.pokecatch.ios` (change it in the project if your signing
  setup needs a different one).
