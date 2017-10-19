## 一. 门户
#### 1.1 用户注册
POST /user/login.do  
> request
```json
username,password
```
> response

fail
```json
{
    "status": 1,
    "msg": "密码错误"
}
```
success
```json
{
    "status": 0,
    "data": {
        "id": 20,
        "username": "echo",
        "phone": null,
        "role": 0,
        "createTime": 1479048325000,
        "updateTime": 1479048325000
    }
}
```
#### 1.2 用户登录
## 二. 后台