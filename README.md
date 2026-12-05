# lupine-template-fullstack-starter

An app with accounts for the web, iOS, Android, macOS and Windows, its API with a database, and an admin site. Made with [Lupine.js](https://github.com/uuware/lupine.js) · [Live demo](https://uuware.github.io/lupine-template-fullstack-starter/)

<!-- screenshots macos=1 windows=13 web=/ ios=1,11 android=11,13 -->
<table>
  <tr><th>macOS</th><th>Windows</th><th>Web</th></tr>
  <tr><td><a href="apps/lupine-template-fullstack-starter/docs/macos-1-home.png"><img src="apps/lupine-template-fullstack-starter/docs/macos-1-home.png" width="253" alt="macOS"></a></td><td><a href="apps/lupine-template-fullstack-starter/docs/windows-13-signed-in.png"><img src="apps/lupine-template-fullstack-starter/docs/windows-13-signed-in.png" width="253" alt="Windows"></a></td><td><a href="apps/lupine-template-fullstack-starter/docs/web-1.png"><img src="apps/lupine-template-fullstack-starter/docs/web-1.png" width="253" alt="Web"></a></td></tr>
</table>
<table>
  <tr><th colspan="2">iOS</th><th colspan="2">Android</th></tr>
  <tr><td><a href="apps/lupine-template-fullstack-starter/docs/ios-1-home.png"><img src="apps/lupine-template-fullstack-starter/docs/ios-1-home.png" width="183" alt="iOS"></a></td><td><a href="apps/lupine-template-fullstack-starter/docs/ios-11-dark.png"><img src="apps/lupine-template-fullstack-starter/docs/ios-11-dark.png" width="183" alt="iOS"></a></td><td><a href="apps/lupine-template-fullstack-starter/docs/android-11-dark.png"><img src="apps/lupine-template-fullstack-starter/docs/android-11-dark.png" width="183" alt="Android"></a></td><td><a href="apps/lupine-template-fullstack-starter/docs/android-13-signed-in.png"><img src="apps/lupine-template-fullstack-starter/docs/android-13-signed-in.png" width="183" alt="Android"></a></td></tr>
</table>
<!-- /screenshots -->

## A new project from it

```bash
npx create-lupine@latest my-site
# choose fullstack-starter
```

## Or this repository

```bash
npm install
cp .env-sample .env                                   # then fill in the keys (CRYPTO_KEY ...)
npm run dev                                           # the site, http://localhost:11080
npm run native -- macos   --app=lupine-template-fullstack-starter --run
npm run native -- ios     --app=lupine-template-fullstack-starter --run
npm run native -- android --app=lupine-template-fullstack-starter --run
npm run native -- windows --app=lupine-template-fullstack-starter --run
npm run native -- test macos --app=lupine-template-fullstack-starter            # its tests
npm run native -- android --app=lupine-template-fullstack-starter --release --env=.env.mobile   # for the stores: WEB.API_BASE_URL of .env.mobile
```

Read `apps/lupine-template-fullstack-starter/README.md` for the first start (the keys of `.env`, the tables of the database) and where each part is. The apps for phones and desktops need their tools (Xcode, Android Studio, Visual Studio): `npx lupine-native doctor` tells what is missing. See [Getting started](https://uuware.github.io/lupine.js/en/native/started).

## GitHub Pages

`npm run build`, then `npm run cp-docs` copies the page to `docs/`; in the settings of the repository, Pages from the `docs` folder of the branch. In a repository of another name, rename the folder `apps/lupine-template-fullstack-starter/web/src/lupine-template-fullstack-starter` and the paths in its `index.tsx`, `index.html`, `404.html` and in `lupine.json`.

---

Powered by [Lupine.js](https://github.com/uuware/lupine.js). If you find it helpful, a star on [GitHub](https://github.com/uuware/lupine.js) is always appreciated ⭐️
