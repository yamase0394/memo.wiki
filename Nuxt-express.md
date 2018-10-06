[テンプレート(多分)](https://github.com/nuxt-community/express-template)

`server/index.js`の`app.use(nuxt.render);`より前に独自APIの設定をしないと404が帰ってくる？

# json送受信
4.16.3以降  
app.use(express.json());する
postのreq.bodyで受信


