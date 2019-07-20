### Install
* Title:	Installation | webpack
  * Url:	https://webpack.js.org/guides/installation/
```
$ npm install webpack --save-dev 
$ npm install webpack-cli --save-dev
$ npm install webpack-dev-server --save-dev 
```
### package.config
```
 "scripts": {
    "start": "webpack --config webpack.config.js --watch --progress --profile",
    "build": "webpack --config webpack.config.js --progress --profile",
    "prod": "webpack --env.NODE_ENV=production --config webpack.config.js --progress"
  },
```