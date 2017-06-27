# kotlin spongycastle
```
val provider = BouncyCastleProvider()
val ecGen = KeyPairGenerator.getInstance("ECDH", provider)
ecGen.initialize(ECGenParameterSpec("prime256v1"), SecureRandom())
val keyPair = ecGen.generateKeyPair()

val params = ECNamedCurveTable.getParameterSpec("prime256v1")
val bpubKey = PublicKeyFactory.createKey(Base64.decode(input.readLine(), Base64.NO_WRAP)) as ECPublicKeyParameters
val pubKey2 = ECPublicKeySpec(bpubKey.q, params)
val kf = KeyFactory.getInstance("ECDH", provider)

val ka = KeyAgreement.getInstance("ECDH", provider)
ka.init(keyPair.private)
ka.doPhase(kf.generatePublic(pubKey2), true)
salt = ka.generateSecret()
```

# C# Bouncy Castle
```
var ecGen = new ECKeyPairGenerator();
var keyGenParam = new KeyGenerationParameters(new SecureRandom(), 256);
ecGen.Init(keyGenParam);
var keyPair = ecGen.GenerateKeyPair();
byte[] bPub;
           
ECPublicKeyParameters otherPartyPublicKey = (ECPublicKeyParameters)PublicKeyFactory.CreateKey(bPub);
IBasicAgreement aKeyAgree = AgreementUtilities.GetBasicAgreement("ECDH");
aKeyAgree.Init(keyPair.Private);
var sharedSecret = aKeyAgree.CalculateAgreement(otherPartyPublicKey);
var secretKey = sharedSecret.ToByteArray();
```