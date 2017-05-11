# Welcome to the iclsi wiki!
### Function register
#### Interface function
>register
#### Request URL
>(local)http://localhost:8080/iclsi/web/user/register  
>(remote)http://17019c8l56.iask.in/web/user/register
#### 提交数据格式
>Content-Type:application/json;
#### HTTP请求方式
>POST
#### 请求JSON模板
`{  
  "email":"ming@qq.com",  
  "password":"123"  
}`
#### 请求参数说明

|参数|必选|类型|说明
|:----|:----|:----|:----
|email|true|string|邮箱
|password|true|string|密码
#### 响应数据格式
>Content-Type:application/json;charset=utf-8;
#### 响应数据模板
`{  
  "register":0    
}` 
#### 响应参数说明
|参数|必选|类型|说明
|:----|:----|:----|:----
|register|true|int|-1:已注册 0:注册不成功 1:注册成功
### Function login
#### Interface function
>login
#### Request URL
>(local)http://localhost:8080/iclsi/web/user/login
>(remote)http://17019c8l56.iask.in/web/user/login
#### 提交数据格式
>Content-Type:application/json;
#### HTTP请求方式
>POST
#### 请求JSON模板
`{  
  "email":"ming@qq.com",  
  "password":"123"  
}`
#### 请求参数说明

|参数|必选|类型|说明
|:----|:----|:----|:----
|email|true|string|邮箱
|password|true|string|密码
#### 响应数据格式
>Content-Type:application/json;charset=utf-8;
#### 响应数据模板
`{  
  "login":0    
}`  
`{
 "login":1, 
 "userId": 3,
  "url": "http://localhost:8080/view/manage.html",
 "token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJleHQiOjE0OTQ0MjkwNDYyMDIsInVpZCI6ImFkbWluIiwiaWF0IjoxNDk0NDI1NDQ2MjAyfQ.qZqRKs-a3Y9gACCXr4U0Cwh0XvC2Ul_ZJ19LTlPG7JM"
}`

#### 响应参数说明
|参数|必选|类型|说明
|:----|:----|:----|:----
|register|true|int|-1:用户不存在 0:登录不成功 1:登录成功  

### Function lockRegister
#### Interface function
>register
#### Request URL
>(local)http://localhost:8080/iclsi/web/clock/register  
>(remote)http://17019c8l56.iask.in/web/clock/register
#### 提交数据格式
>Content-Type:application/json;
#### HTTP请求方式
>POST
#### 请求JSON模板
`{  
  "clockId":123,  
  "password":"123"  
}`
#### 请求参数说明

|参数|必选|类型|说明
|:----|:----|:----|:----
|clockId|true|long|云锁ID
|password|true|string|密码
#### 响应数据格式
>Content-Type:application/json;charset=utf-8;
#### 响应数据模板
`{  
  "register":0    
}` 
#### 响应参数说明
|参数|必选|类型|说明
|:----|:----|:----|:----
|register|true|int|-1:clock已经被注册过 0:clock注册不成功 1:clock注册成功



