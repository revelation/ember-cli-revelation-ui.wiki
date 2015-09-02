Welcome to the ember-cli-revelation-ui wiki!

- [[Development Resources]]
- [[Maintaining Multiple Versions of Ember]]

# Dev Installation
- Clone addon repo
- Cd into addon directory 
- Run `npm link`
- Navigate to project directory
- Run `npm link ember-cli-revelation-ui`
- Open `package.json`
- Add `"ember-cli-revelation-ui": "*",` to `devDependencies`
- Run `ember g ember-cli-revelation-ui` to manually init blueprint
- include in the top of consuming app's `app/styles/app.sass`file the import ref `@import ../../node_modules/ember-cli-revelation-ui/addon/styles/rui-base` (you will have to create file if none exists).