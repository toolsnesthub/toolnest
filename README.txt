# ToolsNestHub PWA files

These files make the GitHub Pages website installable as a Progressive Web App.

## 1. Upload files
Upload `manifest.webmanifest`, `service-worker.js`, and the `icons` folder to the root of the GitHub repository that publishes:
https://toolsnesthub.github.io/toolnest/

The resulting paths must be:
- `/toolnest/manifest.webmanifest`
- `/toolnest/service-worker.js`
- `/toolnest/icons/icon-192.png`
- `/toolnest/icons/icon-512.png`

## 2. Add this inside the `<head>` of index.html
```html
<link rel="manifest" href="/toolnest/manifest.webmanifest">
<meta name="theme-color" content="#10131b">
<link rel="apple-touch-icon" href="/toolnest/icons/icon-192.png">
```

## 3. Add this immediately before `</body>` in index.html
```html
<script>
if ("serviceWorker" in navigator) {
  window.addEventListener("load", () => {
    navigator.serviceWorker.register("/toolnest/service-worker.js")
      .catch((error) => console.error("Service worker registration failed:", error));
  });
}
</script>
```

## 4. Publish
Commit the changes to GitHub and wait for GitHub Pages to update. Then open the website in Chrome on Android and use the browser menu > Install app (or Add to Home screen).

## Offline note
This starter service worker caches the app shell and same-origin files. Tools that rely on third-party CDN libraries or online services may still need an internet connection. This does not yet create an APK; after the PWA is live, it can be packaged for Android using PWABuilder or a Trusted Web Activity workflow.
