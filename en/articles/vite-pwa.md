---
title: "Vite PWA"
description: "Set up a PWA in Vite with @unplugin-pwa/vite: add a Web App Manifest, Service Worker, resource caching, and application updates."
date: 2026-12-22
author: ["vchet", "rudnovd"]
tags: ["build", "pwa", "vite", "vue"]
---

# Vite PWA

**PWA (Progressive Web App)** makes it possible to turn a regular web application into an installable one: add an icon to the home screen, customize the appearance of the application window, and enable access to cached resources without an internet connection.

There are several solutions available for Vite, but instead of the familiar [vite-plugin-pwa](https://www.npmjs.com/package/vite-plugin-pwa), we'll take a look at its successor — [@unplugin-pwa/vite](https://www.npmjs.com/package/@unplugin-pwa/vite). It is a modern, modular library that retains the familiar configuration approach while improving its architecture and support for modern bundlers.

## Installation

Install the dependencies:

- `@unplugin-pwa/vite` — Vite integration responsible for generating the Service Worker and Web App Manifest.
- `@unplugin-pwa/core` — shared types and APIs, including those for virtual modules.
- `magicast` — a utility required by the `generateSW` strategy.

```bash
npm install --save-dev @unplugin-pwa/core @unplugin-pwa/vite magicast // [!=npm auto]
```

⚠️ `@unplugin-pwa/vite` requires Node.js version 22.14.0 or higher.

### TypeScript

To make TypeScript recognize PWA virtual modules, add the following types to `tsconfig.json`:

```json
{
  "compilerOptions": {
    "types": [
      "vite/client",
      "@unplugin-pwa/core/vue"
    ]
  }
}
```

## Vite Configuration

Add the plugin to `vite.config.ts`:

```ts
import { VitePWA } from "@unplugin-pwa/vite";
import PWA_OPTIONS from "./src/constants/pwa-options.ts";

export default defineConfig({
  plugins: [
    Vue(),
    VitePWA(PWA_OPTIONS)
  ]
});
```

We'll move the configuration into a separate file so that the manifest data doesn't take up space in the Vite configuration.

## Web App Manifest and Service Worker

Create `src/constants/pwa-options.ts`:

```ts
import type { ManifestOptions, VitePWAOptions } from "@unplugin-pwa/core";

const manifest: Partial<ManifestOptions> = {
  name: "Application Name",
  short_name: "App",
  id: "application-id",
  description: "Application description",
  start_url: "/",
  display: "standalone",
  dir: "ltr",
  orientation: "portrait",
  theme_color: "#1e1706",
  background_color: "#f9f2e0",
  icons: [
    { src: "icon-192x192.png", sizes: "192x192", type: "image/png" },
    { src: "icon-512x512.png", sizes: "512x512", type: "image/png" }
  ]
};

const pwaOptions: Partial<VitePWAOptions> = {
  registerType: "prompt",
  includeAssets: ["favicon.ico", "robots.txt", "apple-touch-icon.png"],
  manifest,
  generateSW: {
    sourcemap: true,
    cleanupOutdatedCaches: true,
    navigateFallback: "/index.html",
    runtimeCaching: [
      {
        urlPattern: /\.(?:png|jpe?g|svg|webp|woff2)$/,
        handler: "CacheFirst",
        options: {
          cacheName: "asset-cache",
          expiration: {
            maxEntries: 60,
            maxAgeSeconds: 30 * 24 * 60 * 60 // 30 days
          }
        }
      }
    ]
  }
};

export default pwaOptions;
```

### Parameters

The Manifest describes the application to the browser and operating system:

- `name` and `short_name` — the full and short application names;
- `id` — the application identifier;
- `description` — the application description;
- `start_url` — specifies the page from which the application is launched;
- `display` — allows the application to run in a separate window without the browser toolbar;
- `orientation` — the preferred screen orientation;
- `theme_color` — the browser interface color;
- `background_color` — the background color displayed when the application launches;
- `icons` — application icons.

The icons need to be placed in the project's public directory, such as `public/`. Additional static resources listed in `includeAssets` can also be placed there.

The Service Worker is responsible for handling requests and caching resources. In our case, we're using the `generateSW` strategy: the plugin generates the Service Worker automatically, so there's no need to write it manually.

- `cleanupOutdatedCaches` removes outdated caches created by previous versions of the Service Worker;
- `navigateFallback` specifies the HTML file that should be returned when navigating through the SPA.

The `runtimeCaching` configuration enables caching for images and fonts:

- `CacheFirst` — checks the cache first and only makes a network request if the resource is not found;
- `cacheName` — the cache name;
- `maxEntries` — the maximum number of stored resources;
- `maxAgeSeconds` — the resource retention period.

## Update Notification

After a new version of the Service Worker is published, the browser detects the changes and prepares the update. In `prompt` mode, you can choose when to ask the user to reload the application.

For Vue 3, we'll use the Composition API from the virtual module:

```ts
import { useRegisterSW } from "virtual:pwa-register/vue";

const { needRefresh, updateServiceWorker } = useRegisterSW({ immediate: true });
```

Add a button to the interface:

```html
<button v-if="needRefresh" type="button" @click="updateServiceWorker()">
  Update App
</button>
```

`needRefresh` is a reactive value that becomes `true` when a new version is available. When clicked, `updateServiceWorker()` activates the updated Service Worker and reloads the page.

If user confirmation is not required, replace `registerType: "prompt"` with `registerType: "autoUpdate"`. In that case, the application updates automatically and no custom confirmation button is needed.

## Conclusion

By adding just a few dependencies and a small configuration, we've given a regular Vite application PWA support: a manifest, a Service Worker, resource caching, and an update mechanism. We didn't have to write the Service Worker ourselves or deal with the browser's low-level APIs. Most of the work is handled by `@unplugin-pwa/vite`, while still allowing us to control the application's behavior through configuration.
