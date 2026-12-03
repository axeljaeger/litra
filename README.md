# Litra

_Progressive Web App to control logitech Litra Glow streaming lights._

![animation](./litra.gif)

[![Static Badge](https://img.shields.io/badge/Go%20to%20app-404041?logo=cloudflarepages&logoColor=%23ffffff&labelColor=%23F38020)](https://litra.pages.dev/)
[![Unittests](https://github.com/axeljaeger/litra/actions/workflows/unittests.yml/badge.svg)](https://github.com/axeljaeger/litra/actions/workflows/unittests.yml)
[![Lit](https://img.shields.io/badge/Lit-404041?logo=lit)](https://lit.dev)
[![WebHID](https://img.shields.io/badge/WebHID-404041?logo=mdnwebdocs)](https://developer.mozilla.org/en-US/docs/Web/API/WebHID_API)

## Try it out

Litra is hosted on [Cloudflare Pages](https://litra.pages.dev/). There, you can try out the application and if you like it, you can install the app using your browsers PWA installation mechanism.

## Platform support

The technical foundation is the [WebHID API](https://developer.mozilla.org/en-US/docs/Web/API/WebHID_API). This API is only supported on Chrome and Edge and Opera. The application has been successfully tested on both Mac and Windows.

## Development

Litra is developed using TypeScript, Lit, Vite and the WebHID API.

```bash
npm install
npm start
```

Useful scripts:

- `npm run build`
- `npm run test:ci`
- `npm run lint`
- `npm run storybook`
