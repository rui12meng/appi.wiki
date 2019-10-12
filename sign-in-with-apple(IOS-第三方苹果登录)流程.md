### 验证流程相关



客户端 & 应用服务器 & 苹果服务器 之间的交互时序图如下：

（着重看应用服务器与苹果服务器的验证数据）

![TIM截图20191012155927](https://user-images.githubusercontent.com/8722026/66697580-6ff00400-ed09-11e9-9854-10128d17cfe2.png)

整体流程与普通的第三方登录十分类似，同样需要获取用户的ID与token，交由服务端验证本次登录的有效性。

## 前提：客户端完成苹果登录，苹果将会返回如下数据：

### 它的主要属性如下：

    user：用户唯一ID，在一个开发者账户下的APP获取到的是一样的，类似微信开发API中的openid；

    identityToken：「JWT」格式的token，用于验证信息合法性。

    email，givenName，familyName，fullName：用户邮箱，昵称等信息；

    authorizationCode：授权code；

    realUserStatus：是否是“真实用户”，可用于反作弊；

### 例子，端上能提供的数据示例：
    user : ”001254.dad46ee147eb4a7095f9106d01e70c57.0708”
    email : “zlixinios@gmail.com”
    familyName : “zhang”
    givenName: “lixin”
    identityToken ：“eyJraWQiOiJBSURPUEsxIiwiYWxnIjoiUlMyNTYifQ.eyJpc3MiOiJodHRwczovL2FwcGxlaWQuYXBwbGUuY29tIiwiYXVkIjoiY29tLm9rYXkuamlheGlhbyIsImV4cCI6MTU3MDY5MjgyMiwiaWF0IjoxNTcwNjkyMjIyLCJzdWIiOiIwMDEyNTQuZGFkNDZlZTE0N2ViNGE3MDk1ZjkxMDZkMDFlNzBjNTcuMDcwOCIsImNfaGFzaCI6IkRKLW1BY0VfdWl3R2xpZDZKY0VmdWciLCJlbWFpbCI6InpsaXhpbmlvc0BnbWFpbC5jb20iLCJlbWFpbF92ZXJpZmllZCI6InRydWUiLCJhdXRoX3RpbWUiOjE1NzA2OTIyMjJ9.Uxlj9SN5mqpUB_r7QKLBwQN0MwWUudZCLMSy9ntFnvaHD_A47NbEHKGxd-CwbT2LgEPwnTVFLErCf_N3uos2Sj_tSA0Lb_lYM2rxRwgGrJksob_cy8-TLS-k63xYEF36NRG0tyRFIrvmeCQ2Xsrps5wsbz3-N-VEfb8vrgpbWpX3uay2ZIew7Z12XzL3Qp0_VMfMOoOo_fnpd9jDMzV0T_PhtkeQViZBCSkaf9gDCV79YOEMlhgTJpHB9VnRvz9rIy61FS1aHu_BoaNYAyJcU4KWrF7Wo9UvbkHU1r-nneS0N8ccXP32NwmWNaQq9Myz-XHzV2bujkNYMNJVD3KeJA”

    authorizationCode : “c681405d34d3f4309bb22ef6fd62bc373.0.nrsvu.ODXFXHyhzc7UrJv7jaaRHA”

    state： nil
    authorizedScopes: []
    realUserStatus: ASUserDetectionStatusUnknown

其中identityToken是一个经过签名的JSON Web Token(JWT)，它包含了三部分：
header ： 包括了key id 与加密算法
payload ： 
signature ： 用于验证JWT的签名

获取Apple的公共密钥以验证ID令牌签名。

网址：
GET https://appleid.apple.com/auth/keys