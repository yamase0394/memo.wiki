OAuthではなくAPIキーを使う  
youtubeのところを変えれば他のでも使える？
```
const youtube = google.youtube({
  version: "v3",
  auth: "API_KEY"
});
```