### Install
* Title:	Installation | webpack
  * Url:	https://webpack.js.org/guides/installation/
```
$ npm install --save-dev webpack
$ npm install --save-dev webpack-cli
```
### package.config
```
 "scripts": {
    "start": "webpack --config webpack.config.js --watch --progress --profile",
    "build": "webpack --config webpack.config.js --progress --profile",
    "prod": "webpack --env.NODE_ENV=production --config webpack.config.js --progress"
  },
```