# Kotlin
```
//公開鍵を受信
val modulus = BigInteger(1, Base64.decode(base64Modulus, Base64.NO_WRAP))
val exponent = BigInteger(1, Base64.decode(base64Exponent, Base64.NO_WRAP))

//鍵を生成
val pubKeySpec = RSAPublicKeySpec(modulus, exponent)
val keyFactory = KeyFactory.getInstance("RSA")
val pubKey = keyFactory.generatePublic(pubKeySpec)
val cipher = Cipher.getInstance("RSA/ECB/PKCS1Padding")
cipher.init(Cipher.ENCRYPT_MODE, pubKey)
//暗号化して送信
val encrypted = cipher.doFinal(byteArray)
```

# C#
```
//公開鍵、秘密鍵のペアを生成
var rsa = new RSACryptoServiceProvider(2048);
//公開鍵をXMLにエクスポート
var xml = new XmlDocument();
xml.LoadXml(rsa.ToXmlString(false));
//送信
var base64Modulus = xml.GetElementsByTagName("Modulus")[0].InnerText;
var base64Exponent = xml.GetElementsByTagName("Exponent")[0].InnerText;

//解読
var plain = rsa.Decrypt(encrypted, false);
```