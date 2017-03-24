No build task modifications are needed.

1. `npm i angular2-fontawesome --save`
  * https://github.com/travelist/angular2-fontawesome
2. Reference `angular2-fontawesome` in tools/config/project.config.ts
3. Add `Angular2FontawesomeModule` in `web.module.ts`
4. Download font-awesome and place the scss files in `src/client/css/font-awesome/*` and the fonts in `src/client/assets/fonts/*`
5. Update the path of the fonts in src/client/css/font-awesome/_variables.scss to 
```$fa-font-path: "../../assets/fonts" !default;```
6. In `src/client/css/main.scss` I added ```@import 'font-awesome/font-awesome';```

All the fontawesome css is now bundled into main.css. 
Works for dev and production.