Welcome to the ember-cli-revelation-ui wiki!

- [[Development Resources]]
- [[Maintaining Multiple Versions of Ember]]

### Dev Installation
- Clone addon repo
- Cd into addon directory 
- Run `npm link`
- Navigate to project directory
- Run `npm link ember-cli-revelation-ui`
- Open `package.json`
- Add `"ember-cli-revelation-ui": "*",` to `devDependencies`
- Run `ember g ember-cli-revelation-ui` to manually init blueprint
- Include in the top of consuming app's `app/styles/app.sass`file the import ref `@import ../../node_modules/ember-cli-revelation-ui/addon/styles/rui-base` (you will have to create file if none exists).

### Dev Troubleshooting
* if you run into issues when pulling addon updates you may occassionally have to relink your project directory (step #5 above) esp. when deleting `bower_componets` dir.
* if you run into further issues try running from project directory:
`rm -rf bower_components dit && bower cache clean && bower install` then `ember g ember-cli-revelation-ui`