# 用户模块
## 一. 门户
#### 1.1 用户注册
POST /user/register.do  
> request
```json
username,password,email,phone,question,answer
```
> response

success
```json
{
    "status": 0,
    "msg": "注册成功"
}
```
fail
```json
{
    "status": 1,
    "msg": "用户名已存在"
}
```
#### 1.2 用户登录
POST /user/login.do  
> request
```json
username,password
```
> response

success
```json
{
    "status": 0,
    "msg": "登录成功",
    "data": {
        "id": 23,
        "username": "echo8",
        "password": "",
        "email": "yhyecho@gmail.com",
        "phone": "15150658988",
        "question": "你好啊",
        "answer": "你好",
        "role": 0,
        "createTime": 1508395162000,
        "updateTime": 1508395162000
    }
}
```
fail
```json
{
    "status": 1,
    "msg": "密码错误"
}
```
#### 1.3 退出登录
GET /user/logout.do
> request
```json
无参
```
> response
```json
{
    "status": 0
}
```
#### 1.4 获取用户信息
GET /user/get_user_info.do
> request
```json
session
```
> response

success
```json
{
    "status": 0,
    "data": {
        "id": 23,
        "username": "echo8",
        "password": "",
        "email": "yhyecho@gmail.com",
        "phone": "15150658988",
        "question": "你好啊",
        "answer": "你好",
        "role": 0,
        "createTime": 1508395162000,
        "updateTime": 1508395162000
    }
}
```
fail
```json
{
    "status": 1,
    "msg": "用户未登录,无法获取当前用户的信息"
}
```
#### 1.5 重置用户密码(登录状态)
POST /user/reset_password.do
> request
```json
passwordOld,passwordNew,session
```
> response

success
```json
{
    "status": 0,
    "msg": "密码更新成功"
}
```
fail
```json
{
    "status": 1,
    "msg": "旧密码错误"
}
```
#### 1.6 获取用户密保问题(未登录状态)
POST /user/forget_get_question.do
> request
```json
username
```
> response

success 
```json
{
    "status": 0,
    "data": "你好啊"
}
```
fail
```json
{
    "status": 1,
    "msg": "用户不存在"
}
```
#### 1.7 验证用户密保答案并返回token(未登录状态)
> request /user/forget_check_answer.do
```json
username,question,answer
```
> response

success
```json
{
    "status": 0,
    "data": "b1732e66-e344-4ee4-9743-88a5ee4ec73c"
}
```
fail
```json
{
    "status": 1,
    "msg": "问题的答案错误"
}
```
#### 1.8 根据token重置用户密码(未登录状态)
POST /user/forget_reset_password.do
> request
```json
username,passwordNew,forgetToken
```
> response

success
```json
{
    "status": 0,
    "msg": "修改密码成功"
}
```
fail
```json
{
    "status": 1,
    "msg": "token无效或者过期"
}
```
#### 1.9 用户名邮箱等唯一性校验
POST /user/check_valid.do
> request
```json
str,type //type可以是username,email
```
> response
success:
```json
{
    "status": 0,
    "msg": "校验成功"
}
```
fail:
```json
{
    "status": 1,
    "msg": "用户名已存在"
}
```
#### 1.10 获取用户详细信息(登录状态)
GET /user/get_information.do
> request
```json
session
```
> response

success:
```json
{
    "status": 0,
    "data": {
        "id": 23,
        "username": "echo8",
        "password": "",
        "email": "yhyecho@gmail.com",
        "phone": "15150658988",
        "question": "你好啊",
        "answer": "你好",
        "role": 0,
        "createTime": 1508395162000,
        "updateTime": 1508402144000
    }
}
```
fail
```json
{
    "status": 10,
    "msg": "未登录,需要强制登录"
}
```
#### 1.11 更新用户详细信息(登录状态)
POST /user/update_information.do
> request
```json
session, phone,email,question,answer
```
> response

success:
```json
{
    "status": 0,
    "msg": "更新个人信息成功",
    "data": {
        "id": 23,
        "username": "echo8",
        "password": null,
        "email": "yhyecho@126.com",
        "phone": "13914595088",
        "question": "你好哈哈",
        "answer": "我好呢",
        "role": null,
        "createTime": null,
        "updateTime": null
    }
}
```
fail
```json
{
    "status": 1,
    "msg": "用户未登录"
}
```
## 二. 后台
#### 2.1 用户登录
POST /manage/user/login.do 
> request
```json
username,password
```
> response

success
```json
{
    "status": 0,
    "msg": "登录成功",
    "data": {
        "id": 20,
        "username": "admin",
        "password": "",
        "email": null,
        "phone": null,
        "question": null,
        "answer": null,
        "role": 1,
        "createTime": 1508320191000,
        "updateTime": 1508320191000
    }
}
```
fail
```json
{
    "status": 1,
    "msg": "密码错误"
}
```