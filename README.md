# Bartleby & Assoc. screens

The in-session screens (start strip, how-it-works menu, intake card) for the Bartleby & Assoc. Contract Review plugin, bundled as one script so a session can draw a screen with a short loader:

```html
<div id="bartleby" data-screen="intake" data-prefill='{"client":"Acme Co."}'></div>
<script src="https://cdn.jsdelivr.net/gh/MCALLERS/bartleby-screens@v0.1.0/bartleby.js"></script>
```

`data-screen` is `start`, `home` or `intake`. Generated from the plugin's `screens/` folder by `build_bundle.mjs`; don't edit `bartleby.js` by hand. Contains no client data.
