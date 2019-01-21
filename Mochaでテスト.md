package.json
"scripts": {
    "test": "mocha --compilers js:@babel/register",
},

"devDependencies": {
    "@babel/core": "^7.2.2",
    "@babel/plugin-transform-runtime": "^7.2.0",
    "@babel/preset-env": "^7.2.3",
    "@babel/register": "^7.0.0",
    "@babel/runtime": "^7.2.0",
    "mocha": "^5.2.0",
    "rewire": "^4.0.1",
}

rewireはエクスポートしてないやつをテストするのに使う
testフォルダ内のやつ全部やってくれる

.babelrc
{
  "presets": [["@babel/preset-env"]],
  "plugins": ["@babel/plugin-transform-runtime"]
}
