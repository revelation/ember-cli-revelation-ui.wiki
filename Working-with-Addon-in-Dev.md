Clone addon repo
cd into addon directory 
run `npm link`

Navigate to project directory
run `npm link ember-cli-revelation-ui`

Open `package.json`
add `"ember-cli-revelation-ui": "*",` to `devDependencies`
run `ember g ember-cli-revelation-ui` to manually init blueprint