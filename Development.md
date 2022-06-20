## Build
- This project uses [yarn](https://yarnpkg.com)
- Run `yarn` to install dependencies before developing
- The app entry point is located in `/src/app.tsx`
- The SCSS stylesheets are all imported in `app.tsx`
- Build the app once with `yarn build`. This needs to be done before the `watch` command works.
- For development, you can run `yarn watch` to live update the files as you save them. This works well when paired with `spicetify watch -a`, to live reload spotify as the files are saved.
- Refer to the [Spicetify Creator](https://github.com/spicetify/spicetify-creator) [docs](https://spicetify.app/docs/development/spicetify-creator) for more information