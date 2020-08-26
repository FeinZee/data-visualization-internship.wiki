## Step 1 登录授权
* 访问 http://openapi.baidu.com/oauth/2.0/authorize?response_type=code&client_id={CLIENT_ID}&redirect_uri={REDIRECT_URI}&scope=basic&display=popup
* 登录百度账号，得到授权码
### 参数说明
|参数|说明|备注|
|:-:|:-:|:-:|
|{CLIENT_ID}|API Key||
|{REDIRECT_URI}|回调URL|填"oob"即可，跳转到百度的授权页|


## Step 2 换取access_token
* 访问 http://openapi.baidu.com/oauth/2.0/token?grant_type=authorization_code&code={CODE}&client_id={CLIENT_ID}&client_secret={CLIENT_SECRET}&redirect_uri={REDIRECT_URI}
* 将得到的`access_token`和`refresh_token`存起来，之后接口请求都会用到`access_token`
### 参数说明
|参数|说明|备注|
|:-:|:-:|:-:|
|{CODE}|授权码|上个步骤得到的授权码|
|{CLIENT_ID}|API Key||
|{CLIENT_SECRET}|Secret Key||
|{REDIRECT_URI}|回调URL|填"oob"即可|
### 注意事项
`access_token`的有效期为一个月，如需更新`access_token`，请参考[文档](https://tongji.baidu.com/api/manual/Chapter2/openapi.html)第7点

## Step 3 后续开发
根据[文档](https://tongji.baidu.com/api/manual/Chapter1/overview_getTimeTrendRpt.html)开发即可