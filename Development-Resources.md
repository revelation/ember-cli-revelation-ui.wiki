##Developement Tricks

**Managing Dependencies**
http://www.ember-cli.com/managing-dependencies/



### Developing npm addons locally

You can link to an addon locally and all changes will immediately be available in any project folder that is linked:
- run `npm link` from addon root folder
- run `npm link <addon-name>` in consuming project's root folder
http://www.devthought.com/2012/02/17/npm-tricks/

**Show hidden folders in the finder**

    defaults write com.apple.finder AppleShowAllFiles YES
