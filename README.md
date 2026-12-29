# EmotionCity — demo (GitHub Pages)

Статичен демо билд на прототипа EmotionCity (SvelteKit, adapter-static, `paths.base = /emotioncity-demo`).

- Живо демо: https://inzoner.github.io/emotioncity-demo/ (страници: `/`, `/karta`, `/dnevnik`, `/sos`)
- Изходник: `InZoner/boilerplate-stack`, клон `feat/ec4-web-prototype` (този репо съдържа САМО билда)
- Офлайн: service worker кешира всички страници; проверено с Playwright (0 конзолни грешки, 4/4 страници офлайн)
- Това репо е само за преглед/демо, не е production.

## Как се пребилдва

Билдът е направен от копие на `InZoner/boilerplate-stack` @ `feat/ec4-web-prototype` с `PAGES-BUILD.diff` (в това репо):
`paths.base = process.env.BASE_PATH`, връзките през `$app/paths`, favicon в `static/`.

    BASE_PATH=/emotioncity-demo pnpm --filter web build   # → apps/web/build
    cp -a apps/web/build/. <това репо>/
