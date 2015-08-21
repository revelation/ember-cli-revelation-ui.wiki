# Resources

### Gotchas
Make sure to move `"ember-cli-htmlbars": "0.7.9"` to `dependencies` not `devDependencies`
Need to update qunit to run tests


### For google fonts
Injecting stuff from addon using the content-for hook
- https://howtoember.wordpress.com/2015/06/06/ember-cli-addons-content-for-hooks/

### ember-cli-sass 
Configuration options for modifying sass compilation settings
- https://github.com/aexmachina/ember-cli-sass

### Asset Compilation
Docs on how asset compilation goes down in ember-cli
- http://www.ember-cli.com/asset-compilation/

### Managing Dependencies
- http://www.ember-cli.com/managing-dependencies/

### Importing fonts in via index.js in addon
Example happened upon, for future use
https://github.com/lifegadget/ember-cli-bootstrap-sassy/blob/master/index.js

### Linking npm addons locally
You can link to an addon locally and all changes will immediately be available in any project folder that is linked:
- run `npm link` from addon root folder
- run `npm link <addon-name>` in consuming project's root folder
http://www.devthought.com/2012/02/17/npm-tricks/

*This may be the issue*

- http://justjs.com/posts/npm-link-developing-your-own-npm-modules-without-tears

### Show hidden folders in the finder
`defaults write com.apple.finder AppleShowAllFiles YES`
