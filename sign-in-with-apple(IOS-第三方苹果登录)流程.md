## 第三方登录：

现已成为主流的登录方式，为给用户带来更好的跨平台和跨设备体验，苹果今年（2019）也推出属于自己的第三方登录服务----Sign in With Apple.

新功能引吐槽&争议。

## APP端授权登录 实战：

* 官方文档：https://developer.apple.com

    目前提供的文档不能叫做开发文档；因为参数如何解析？与IOS服务器如何交互？返回什么才算解析成功？统统没有~

* 重点说明苹果授权登录后端如何验证

    首先看一下客户端 & 应用服务器 & 苹果服务器 之间的交互时序图如下：

   （着重看应用服务器与苹果服务器的验证数据）

![TIM截图20191012155927](https://user-images.githubusercontent.com/8722026/66697580-6ff00400-ed09-11e9-9854-10128d17cfe2.png)

整体流程与普通的第三方登录十分类似，同样需要获取用户的ID与token，交由服务端验证本次登录的合法性和有效性。

先说一下背景（OKAY+APP使用第三方登录的实现方式）

*  我们用客户端登录后获取到的苹果提供的真实数据实操模拟一下该过程。

### 前提：客户端完成苹果登录，苹果将会返回如下数据：

    它的主要属性如下：

    user：用户唯一ID，在一个开发者账户下的APP获取到的是一样的，类似微信开发API中的openid；

    identityToken：「JWT」格式的token，用于验证信息合法性。

    email，givenName，familyName，fullName：用户邮箱，昵称等信息；

    authorizationCode：授权code；

    realUserStatus：是否是“真实用户”，可用于反作弊；

    具体端上提供的真实数据示例：

    user : ”001254.dad46ee147eb4a7095f9106d01e70c57.0708”

    email : “zlixinios@gmail.com”

    familyName : “zhang”

    givenName: “lixin”

    identityToken ：“eyJraWQiOiJBSURPUEsxIiwiYWxnIjoiUlMyNTYifQ.eyJpc3MiOiJodHRwczovL2FwcGxlaWQuYXBwbGUuY29tIiwiYXVkIjoiY29tLm9rYXkuamlheGlhbyIsImV4cCI6MTU3MDY5MjgyMiwiaWF0IjoxNTcwNjkyMjIyLCJzdWIiOiIwMDEyNTQuZGFkNDZlZTE0N2ViNGE3MDk1ZjkxMDZkMDFlNzBjNTcuMDcwOCIsImNfaGFzaCI6IkRKLW1BY0VfdWl3R2xpZDZKY0VmdWciLCJlbWFpbCI6InpsaXhpbmlvc0BnbWFpbC5jb20iLCJlbWFpbF92ZXJpZmllZCI6InRydWUiLCJhdXRoX3RpbWUiOjE1NzA2OTIyMjJ9.Uxlj9SN5mqpUB_r7QKLBwQN0MwWUudZCLMSy9ntFnvaHD_A47NbEHKGxd-CwbT2LgEPwnTVFLErCf_N3uos2Sj_tSA0Lb_lYM2rxRwgGrJksob_cy8-TLS-k63xYEF36NRG0tyRFIrvmeCQ2Xsrps5wsbz3-N-VEfb8vrgpbWpX3uay2ZIew7Z12XzL3Qp0_VMfMOoOo_fnpd9jDMzV0T_PhtkeQViZBCSkaf9gDCV79YOEMlhgTJpHB9VnRvz9rIy61FS1aHu_BoaNYAyJcU4KWrF7Wo9UvbkHU1r-nneS0N8ccXP32NwmWNaQq9Myz-XHzV2bujkNYMNJVD3KeJA”

    authorizationCode : “c681405d34d3f4309bb22ef6fd62bc373.0.nrsvu.ODXFXHyhzc7UrJv7jaaRHA”

    state： nil

    authorizedScopes: []

    realUserStatus: ASUserDetectionStatusUnknown


如果我们没有自己的用户体系；完全依赖第三方登录；则需要根据code获取access_token；作为用户的登录状态校验；不过我们目前有自己的用户体系；我们使用第三方登录其实就是授权绑定；用我们用户体系的token作为用户的登录状态。

所以我们只校验identityToken的合法性即可。

## 我们如何校验identityToken？先了解下它是如何生成的。

identityToken 就是JWT结构，JWT（Json Web Token）是目前最流行的跨域身份验证解决方案。

jwt通过客户端保存数据，而服务器根本不保存会话数据，每个请求都被发送回服务器。
即当用户与服务器通信时，客户在请求中发回Json对象。服务器仅依赖这个JSON对象来标识用户。为了防止用户篡改数据，服务器将在生成对象时添加签名。


首先了解下JWT数据结构，以identityToken为例：

JWT是一个很长的字符串，字符之间通过"."分隔符分为三个子串。**_注意JWT对象为一个长字串，各字串之间也没有换行符_**。

每一个子串表示了一个功能块，总共有以下三个部分：
JWT头、有效载荷和签名。

    header ： 包括了key id 与加密算法
    payload ： 有效信息(主题内容部分)
    signature ： 用于验证数据有效的签名

    Header base64解码示例：

    {
        "kid":"AIDOPK1",

        "alg":"RS256"  //加密算法
    }

    Payload base64解码之后示例：

    {

        "iss":"https://appleid.apple.com", //签发机构，苹果

        "aud":"com.okay.jiaxiao", //接收者，目标app

        "exp":1570692822, //令牌到期时间  （说明：_**过期时间10分钟**_）

        "iat":1570692222, //令牌生成时间

        "sub":"001254.dad46ee147eb4a7095f9106d01e70c57.0708", //用户uid

        "c_hash":"DJ-mAcE_uiwGlid6JcEfug",

        "email":"zlixinios@gmail.com",

        "email_verified":"true",

        "auth_time":1570692222

    }

Signature ：签名哈希（苹果服务器的生成规则）

而Signature部分就是对Header及Payload两部分内容按指定算法进行签名（Apple目前采用的是RS256的非对称加密算法），确保数据不会被篡改：

Signature = HMACSHA256(base64UrlEncode(header) + "." + base64UrlEncode(payload),secret)

说明：

~ HMACSHA256代表具体的加密算法；
~ secret为密钥（苹果服务器生成的私钥文件）；

Apple会使用私钥（也即为上面的secret）对Header及Payload加密，获取Signature；

将Header，Payload及Signature信息包装为JWT格式文件，即是identityToken；

校验用户登录的token是否有效。
# 服务端在客户端获取到的identityToken；验证签名步骤：

1. decode出JWT的三个部分，校验第三部分的签名
2. 从appleid.apple.com/auth/keys中获取公钥，并将公钥转换由JWK转换为pem。
3. 使用公钥验证指定数据（header和payload）的签名signature是否正确（公钥必须是用于签名的私钥相对应的公钥）


PHP ：使用openssl_verify()验证签名；需要的参数：
openssl_verify ( string $data , string $signature , mixed $pub_key_id [, mixed $signature_alg = OPENSSL_ALGO_SHA1 ] )

说明：

data：header.payload

signature: signature

pub_key_id： PEM 格式的密钥, 比如, "-----BEGIN PUBLIC KEY----- MIIBCgK..." 

signature_alg：加密算法

签名校验demo示例：

1. jwt转pem；使用jwt-to-pem（nodejs中的一个node模块）（将json网络密钥转换为PEM以供OpenSSL）

    示例：

    var jwkToPem = require("jwk-to-pem"),

    jwt = require('jsonwebtoken');

    var jwk = {

            "kty": "RSA",

            "kid": "AIDOPK1",

            "use": "sig",

            "alg": "RS256",

            "n": "lxrwmuYSAsTfn-lUu4goZSXBD9ackM9OJuwUVQHmbZo6GW4Fu_auUdN5zI7Y1dEDfgt7m7QXWbHuMD01HLnD4eRtY-RNwCWdjNfEaY_esUPY3OVMrNDI15Ns13xspWS3q-13kdGv9jHI28P87RvMpjz_JCpQ5IM44oSyRnYtVJO-320SB8E2Bw92pmrenbp67KRUzTEVfGU4-obP5RZ09OxvCr1io4KJvEOjDJuuoClF66AT72WymtoMdwzUmhINjR0XSqK6H0MdWsjw7ysyd_JhmqX5CAaT9Pgi0J8lU_pcl215oANqjy7Ob-VMhug9eGyxAWVfu_1u6QJKePlE-w",

            "e": "AQAB"

        },

    pem = jwkToPem(jwk);

    console.log( pem );


2. 校验。

    checkToken.php(验证)。

其实PHP有很多现成的jwt包：

可以在这里查看：https://jwt.io/

我在项目中使用的firebase

composer安装依赖：composer require firebase/php-jwt

或者直接git下载：https://github.com/firebase/php-jwt


## 如何获取公钥？
获取Apple的公共密钥以验证ID令牌签名。

苹果提供了统一接口网址：

GET https://appleid.apple.com/auth/keys

目前公钥都是一样且不变的；后续是否会更新/或变更策略，未知（文档没有体现）。

公钥如何转换为PEM格式？（两种方式）

一. 在线转化，直接使用。

在线转化：https://8gwifi.org/jwkconvertfunctions.jsp

二.jwk-to-pem

说明：https://www.javascriptcn.com/read-44289.html

执行：https://npm.runkit.com/jwk-to-pem

## JWT用法：

客户端接收服务器返回的JWT，将其存储在Cookie或localStorage中。

客户端在与服务器交互中都会带JWT。如果将它存储在Cookie中，就可以自动发送，但是不会跨域，因此一般是将它放入HTTP请求的Header Authorization字段中。

当跨域时，也可以将JWT被放置于POST请求的数据主体中。
