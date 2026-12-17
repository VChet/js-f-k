---
title: "Vite PWA"
description: "Настраиваем PWA в Vite используя @unplugin-pwa/vite: добавляем Web App Manifest, Service Worker, кэширование ресурсов и обновление приложения."
date: 2026-12-22
author: ["vchet", "rudnovd"]
tags: ["build", "pwa", "vite", "vue"]
discussionId: 69
---

# Vite PWA

**PWA (Progressive Web App)** позволяет превратить обычное веб-приложение в устанавливаемое: добавить иконку на главный экран, настроить внешний вид окна и обеспечить работу с кэшированными ресурсами без подключения к интернету.

Для Vite существует несколько решений, но вместо привычного [vite-plugin-pwa](https://www.npmjs.com/package/vite-plugin-pwa) рассмотрим его преемника — [@unplugin-pwa/vite](https://www.npmjs.com/package/@unplugin-pwa/vite). Это современная модульная библиотека, которая сохраняет привычный подход к настройке, но развивает архитектуру и поддержку современных сборщиков.

## Установка

Устанавливаем зависимости

- `@unplugin-pwa/vite` — интеграция с Vite, отвечающая за генерацию Service Worker и Web App Manifest.
- `@unplugin-pwa/core` — общие типы и API, в том числе для виртуальных модулей.
- `magicast` — утилита, необходимая для стратегии `generateSW`.

```bash
npm install --save-dev @unplugin-pwa/core @unplugin-pwa/vite magicast // [!=npm auto]
```

⚠️ Для работы `@unplugin-pwa/vite` требуется Node.js версии 22.14.0 или выше.

### TypeScript

Чтобы TypeScript распознавал виртуальные модули PWA, в `tsconfig.json` необходимо добавить типы:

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

## Настройка Vite

Подключаем плагин в `vite.config.ts`:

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

Конфигурацию вынесем в отдельный файл, чтобы данные манифеста не занимали место в конфигурации Vite.

## Web App Manifest и Service Worker

Создаём `src/constants/pwa-options.ts`:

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

### Параметры

Manifest описывает приложение для браузера и операционной системы:

- `name` и `short_name` — полное и короткое название приложения;
- `id` — идентификатор;
- `description` — описание;
- `start_url` — определяет страницу, с которой запускается приложение;
- `display` — позволяет запускать приложение в отдельном окне без панели браузера;
- `orientation` — предпочтительная ориентация экрана;
- `theme_color` — цвет интерфейса браузера;
- `background_color` — цвет фона при запуске;
- `icons` — иконки приложения.

Иконки потребуется разместить в публичной директории проекта, например `public/`. Там же могут находиться дополнительные статические ресурсы, перечисленные в `includeAssets`.

Service Worker отвечает за обработку запросов и кэширование ресурсов. В нашем случае используется стратегия `generateSW`: плагин самостоятельно генерирует Service Worker, поэтому писать его вручную не придётся.

- `cleanupOutdatedCaches` удаляет устаревшие кэши, созданные предыдущими версиями Service Worker;
- `navigateFallback` задаёт HTML-файл, который должен возвращаться при навигации по SPA-приложению.

В `runtimeCaching` настроено кэширование изображений и шрифтов:

- `CacheFirst` — сначала проверяет кэш и только при отсутствии ресурса обращается к сети;
- `cacheName` — название кэша;
- `maxEntries` — максимальное количество сохранённых ресурсов;
- `maxAgeSeconds` — срок хранения ресурсов.

## Уведомление об обновлении

После публикации новой версии Service Worker браузер обнаружит изменения и подготовит обновление. В режиме `prompt` можно самостоятельно решить, когда предложить пользователю перезагрузить приложение.

Для Vue 3 используем Composition API из виртуального модуля:

```ts
import { useRegisterSW } from "virtual:pwa-register/vue";

const { needRefresh, updateServiceWorker } = useRegisterSW({ immediate: true });
```

Добавляем кнопку в интерфейс

```html
<button v-if="needRefresh" type="button" @click="updateServiceWorker()">
  Update App
</button>
```

`needRefresh` — реактивное значение, которое станет `true`, когда будет доступна новая версия. При нажатии `updateServiceWorker()` активирует обновлённый Service Worker и перезагружает страницу.

Если подтверждение пользователя не требуется, вместо `registerType: prompt` можно использовать `registerType: autoUpdate`. В таком случае приложение будет обновляться автоматически, а собственная кнопка подтверждения не понадобится.

## Итог

Добавив всего несколько зависимостей и небольшую конфигурацию, обычное Vite-приложение получило поддержку PWA: манифест, Service Worker, кэширование ресурсов и механизм обновления. Нам не пришлось самостоятельно писать Service Worker или разбираться с низкоуровневым API браузера. Большую часть работы взял на себя `@unplugin-pwa/vite`, оставляя нам возможность управлять поведением приложения через конфигурацию.
