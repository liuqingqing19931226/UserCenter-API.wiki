# 用户注册
> 请求路径 http://172.16.30.106:9001/uaa
## 用户注册-发送短信验证码

1. 请求路径 **GET /SendRegistrationSms**
2. 请求参数 

Name | Type | Description | NOT NULL
---|---|---|---
phoneNumber | String | 手机号18094710151 | 是
platformNo | String | 平台标识0001 | 是
3. 响应 

Name | Type | Description 
---|---|---
phoneBizId | String | 流水号
requestId | String | 请求ID
4. 示例

```
{
    "code": "OK",
    "phoneBizId": "257606020408689809^0",
    "requestId": "58354E61-E460-4A08-BD8E-09C63A1DD91C"
}
```
## 用户注册-创建用户

1. 请求路径 **GET /CreateUserByPhone**
2. 请求参数 

Name | Type | Description | NOT NULL
---|---|---|---
phoneNumber | String | 手机号18094710151 | 是
phoneCode | String | 验证码260548 | 是
phoneBizId | String | 流水号257606020408689809^0 | 是
password | String | 密码123456 | 是
userType | String | 用户类型1、个人用户 2、企业用户 | 是
3. 响应 

Name | Type | Description 
---|---|---
requestId | String | 请求ID
userId | String | 用户Id

4. 示例

```
{
    "code": "OK",
    "requestId":"cad8c708-e19f-492b-8096-7e14682bd9fe",
    "userId":260074
}
```

## 用户注册-通过手机号查询用户详情

1. 请求路径 **GET /DescribeUserByPhone**
2. 请求参数 

Name | Type | Description | NOT NULL
---|---|---|---
phoneNumber | String | 手机号18094710151 | 是

3. 响应 

Name | Type | Description 
---|---|---
code | String | OK
requestId | String | 请求ID
userId | String | 用户Id
phoneNumber | String | 手机号18094710151
avatar | String |头像
4. 示例

```
{
    "code": "OK",
    "requestId": "4e1e4e9a-e04c-4cce-b08f-a71c5e2428fe",
    "userId": 260074,
    "phoneNumber": "18094710151",
    "avatar": null
}
```

# 获取登录令牌

1. 请求路径 ** GET /CreateJwtCredentialsToken**
2. 请求参数 

Name | Type | Description | NOT NULL
---|---|---|---
account | String | 手机号18094710151 | 是
password | String | 密码123456 | 是
3. 响应 

Name | Type | Description 
---|---|---
code | String | 流水号
token | String | 认证令牌
4. 示例

```
{
    "code": "Ok",
    "token": "eyJhbGciOiJIUzUxMiJ9.eyJpZCI6MjYwMDc0LCJ1c2VybmFtZSI6IjE4MDk0NzEwMTUxIiwicGFzc3dvcmQiOiIkMmEkMTIkOWVBOHl0SWFFNGF3UXNmc2F3clVwT3VMYkZLNVl4dmEvY2ZacjFGMDRUeUlTVXdqeVgzQi4iLCJwaG9uZSI6IjE4MDk0NzEwMTUxIiwiZW1haWwiOm51bGwsImF2YXRhciI6bnVsbCwidHlwZSI6MSwicGhvbmVWZXJpZmllZCI6dHJ1ZSwiZW1haWxWZXJpZmllZCI6ZmFsc2UsImFjY291bnROb25FeHBpcmVkIjpudWxsLCJhY2NvdW50Tm9uTG9ja2VkIjpudWxsLCJjcmVkZW50aWFsc05vbkV4cGlyZWQiOm51bGwsImVuYWJsZWQiOm51bGwsImNyZWF0ZVRpbWUiOm51bGwsIm1vZGlmeVRpbWUiOm51bGwsImlhdCI6MTUyMDU2MDYzMiwiZXhwIjoxNTIwNTYyNDMyfQ.TFqoIofAx0bbICS6uPizcOkzqrW3jFNGlsEw-vah3oU8sSJhTuhqT9QJ-_zNHhoa6Xm6BckE_mwX1HsKsgMljQ"
}
```