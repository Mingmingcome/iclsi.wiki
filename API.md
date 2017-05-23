# Welcome to the iclsi wiki!
### Function register(用户注册)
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
### Function login(用户登录)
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
|login|true|int|-1:用户不存在 0:登录不成功 1:登录成功  
|userId|true|long|用户ID 
|token|true|String|token

### Function lockRegister(云锁注册)
#### Interface function
>register
#### Request URL
>(local)http://localhost:8080/iclsi/web/clock/{userId}/register  
>(remote)http://17019c8l56.iask.in/web/clock/{userId}/register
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

### Function 查询用户云锁
#### Interface function
>clockList
>通过用户ID来查询相关联的全部云锁
#### Request URL
>(local)http://localhost:8080/iclsi/web/userClock/{userId}/clockList
>(remote)http://17019c8l56.iask.in/web/userClock/{userId}/clockList
#### HTTP请求方式
>GET
#### 请求模板
`http://localhost:8080/iclsi/web/userClock/1/clockList`
#### 请求参数说明

|参数|必选|类型|说明
|:----|:----|:----|:----
|userId|true|long|用户ID
#### 响应数据格式
>List<Clock>
#### 响应数据模板
`[
  {
    "user_id": 40,
    "authority": 0,
    "clock_id": 123456,
    "state": 0
  },
  {
    "user_id": 40,
    "authority": 0,
    "clock_id": 123456789567656,
    "state": 0
  }
]` 
#### 响应参数说明
|参数|必选|类型|说明
|:----|:----|:----|:----
|clock_id|true|long|云锁ID
|authority|true|int|权限
|password|true|String|锁密码
|state|true|int|云锁状态

### Function 查询云锁某权限用户
#### Interface function
>userList
>通过云锁ID来查询相关联的全部用户
#### Request URL
>(local)http://localhost:8080/iclsi/web/userClock/{clockId}/userList
>(remote)http://17019c8l56.iask.in/web/userClock/{clockId}/userList
#### HTTP请求方式
>GET
#### 请求模板
`http://localhost:8080/iclsi/web/userClock/121/userList`
#### 请求参数说明

|参数|必选|类型|说明
|:----|:----|:----|:----
|clockId|true|long|云锁ID
#### 响应数据格式
>List<User>
#### 响应数据模板
`[
  {
    "user_id": 3,
    "authority": 2,
    "clock_id": 121,
    "email": "33@qq.com"
  },
  {
    "user_id": 4,
    "authority": 1,
    "clock_id": 121,
    "name": "name",
    "email": "333@qq.com"
  }
]` 
#### 响应参数说明
|参数|必选|类型|说明
|:----|:----|:----|:----
|user_id|true|long|用户ID
|authority|true|int|权限
|state|true|int|云锁状态

### Function 查询云锁某权限用户
#### Interface function
>userList
>通过云锁ID和权限(authority)来查询相关联的用户
#### Request URL
>(local)http://localhost:8080/iclsi/web/userClock/{clockId}/{authority}/userList
>(remote)http://17019c8l56.iask.in/web/userClock/{clockId}/{authority}/userList
#### HTTP请求方式
>GET
#### 请求模板
`http://localhost:8080/iclsi/web/userClock/1/1/userList`
#### 请求参数说明

|参数|必选|类型|说明
|:----|:----|:----|:----
|clockId|true|long|云锁ID
#### 响应数据格式
>List<User>
#### 响应数据模板
`[
  {
    "password": "a58bff9259f084eca5b81cd8ae4b7425",
    "user_id": 1,
    "email": "390@qq.com"
  }
]` 
#### 响应参数说明
|参数|必选|类型|说明
|:----|:----|:----|:----
|user_id|true|long|用户ID
|authority|true|int|权限
|password|true|String|用户密码
|state|true|int|云锁状态

### Function 查询云锁高级用户
#### Interface function
>vipUserList
>通过云锁ID来查询相关联的高级用户
#### Request URL
>(local)http://localhost:8080/iclsi/web/userClock/{clockId}/vipUserList
>(remote)http://17019c8l56.iask.in/web/userClock/{clockId}/vipUserList
#### HTTP请求方式
>GET
#### 请求模板
`http://localhost:8080/iclsi/web/userClock/1/vipUserList`
#### 请求参数说明

|参数|必选|类型|说明
|:----|:----|:----|:----
|clockId|true|long|云锁ID
#### 响应数据格式
>List<User>
#### 响应数据模板
`[
  {
    "password": "a58bff9259f084eca5b81cd8ae4b7425",
    "user_id": 1,
    "email": "390@qq.com"
  }
]` 
#### 响应参数说明
|参数|必选|类型|说明
|:----|:----|:----|:----
|user_id|true|long|用户ID
|authority|true|int|权限
|password|true|String|用户密码
|state|true|int|云锁状态

### Function 查询云锁普通用户
#### Interface function
>normalUserList
>通过云锁ID来查询相关联的普通用户
#### Request URL
>(local)http://localhost:8080/iclsi/web/userClock/{clockId}/normalUserList
>(remote)http://17019c8l56.iask.in/web/userClock/{clockId}/normalUserList
#### HTTP请求方式
>GET
#### 请求模板
`http://localhost:8080/iclsi/web/userClock/1/normalUserList`
#### 请求参数说明

|参数|必选|类型|说明
|:----|:----|:----|:----
|clockId|true|long|云锁ID
#### 响应数据格式
>List<User>
#### 响应数据模板
`[
  {
    "password": "a58bff9259f084eca5b81cd8ae4b7425",
    "user_id": 1,
    "email": "390@qq.com"
  }
]` 
#### 响应参数说明
|参数|必选|类型|说明
|:----|:----|:----|:----
|user_id|true|long|用户ID
|authority|true|int|权限
|password|true|String|用户密码
|state|true|int|云锁状态

### Function openClock(开锁)
#### Interface function
>open
>开锁并记录开锁记录
#### Request URL
>(local)http://localhost:8080/iclsi/web/clock/{clockId}/{userId}/open
>(remote)http://17019c8l56.iask.in/web/clock/{clockId}/{userId}/open
#### HTTP请求方式
>GET
#### 请求模板
`http://localhost:8080/iclsi/web/clock/1/1/open`
#### 请求参数说明

|参数|必选|类型|说明
|:----|:----|:----|:----
|clockId|true|long|云锁ID
|userId|true|long|用户ID
#### 响应数据格式
>application/json;charset=UTF-8
#### 响应数据模板
`{
  "success": false
}` 
#### 响应参数说明
|参数|必选|类型|说明
|:----|:----|:----|:----
|success|true|boolean|false:开锁失败 true:开锁成功

### Function closeClock(上锁)
#### Interface function
>close
>上锁并记录上锁记录
#### Request URL
>(local)http://localhost:8080/iclsi/web/clock/{clockId}/{userId}/close
>(remote)http://17019c8l56.iask.in/web/clock/{clockId}/{userId}/close
#### HTTP请求方式
>GET
#### 请求模板
`http://localhost:8080/iclsi/web/clock/1/1/close`
#### 请求参数说明

|参数|必选|类型|说明
|:----|:----|:----|:----
|clockId|true|long|云锁ID
|userId|true|long|用户ID
#### 响应数据格式
>application/json;charset=UTF-8
#### 响应数据模板
`{
  "success": false
}` 
#### 响应参数说明
|参数|必选|类型|说明
|:----|:----|:----|:----
|success|true|boolean|false:上锁失败 true:上锁成功

### Function ClockRecord(查询开关锁记录)
#### Interface function
>clockRecord
>通过clockId查询云锁开关锁记录
#### Request URL
>(local)http://localhost:8080/iclsi/web/clockRecord/{clockId}/clockRecord
>(remote)http://17019c8l56.iask.in/web/clockRecord/{clockId}/clockRecord
#### HTTP请求方式
>GET
#### 请求模板
`http://localhost:8080/iclsi/web/clockRecord/1/clockRecord`
#### 请求参数说明

|参数|必选|类型|说明
|:----|:----|:----|:----
|clockId|true|long|云锁ID
#### 响应数据格式
>application/json;charset=UTF-8
#### 响应数据模板
`[
  {
    "clockRecordId": 2,
    "userId": 1,
    "clockId": 1,
    "time": 1494493181000,
    "state": 1
  },
  {
    "clockRecordId": 3,
    "userId": 1,
    "clockId": 1,
    "time": 1494493548000,
    "state": 1
  }  
}` 
#### 响应参数说明
|参数|必选|类型|说明
|:----|:----|:----|:----
|clockRecordId|true|int|云锁开关记录ID
|clockId|true|long|云锁ID
|userId|true|long|用户ID
|time|true|Timestamp|操作时间戳
|state|true|int|0 = 关锁，1 = 开锁

### Function AddUserClock(申请云锁用户)
#### Interface function
>request
>申请云锁用户(申请云锁用户默认权限是2即普通用户)
#### Request URL
>(local)http://localhost:8080/iclsi/web/userClock/request
>(remote)http://17019c8l56.iask.in/web/userClock/request
#### 提交数据格式
>Content-Type:application/json;charset=utf-8;
#### HTTP请求方式
>POST
#### 请求JSON模板
`{  
  "clockId":1,  
  "userId":4 
}`
#### 请求参数说明

|参数|必选|类型|说明
|:----|:----|:----|:----
|clockId|true|long|云锁ID
|userId|true|long|用户ID
#### 响应数据格式
>application/json;charset=UTF-8
#### 响应数据模板
`{
  "success": false
}` 
#### 响应参数说明
|参数|必选|类型|说明
|:----|:----|:----|:----
|success|true|boolean|false:申请云锁用户失败 true:申请云锁用户成功

### Function AddUserClock(添加云锁用户)
#### Interface function
>addUserClock
>添加云锁用户(添加云锁用户默认权限是1即高级用户)
#### Request URL
>(local)http://localhost:8080/iclsi/web/userClock/put
>(remote)http://17019c8l56.iask.in/web/userClock/put
#### 提交数据格式
>Content-Type:application/json;charset=utf-8;
#### HTTP请求方式
>POST
#### 请求JSON模板
`{  
  "clockId":1,  
  "userId":4 
}`
#### 请求参数说明

|参数|必选|类型|说明
|:----|:----|:----|:----
|clockId|true|long|云锁ID
|userId|true|long|用户ID
#### 响应数据格式
>application/json;charset=UTF-8
#### 响应数据模板
`{
  "success": false
}` 
#### 响应参数说明
|参数|必选|类型|说明
|:----|:----|:----|:----
|success|true|boolean|false:添加云锁用户失败 true:添加云锁用户成功

### Function PasswordModification(修改云锁密码)
#### Interface function
>passwordModification
>修改密码
#### Request URL
>(local)http://localhost:8080/iclsi/web/clock/passwordModification
>(remote)http://17019c8l56.iask.in/web/clock/passwordModification
#### 提交数据格式
>Content-Type:application/json;charset=utf-8;
#### HTTP请求方式
>POST
#### 请求JSON模板
`{  
  "clockId":"ming@qq.com",  
  "password":"123"  
}`
#### 请求参数说明

|参数|必选|类型|说明
|:----|:----|:----|:----
|clockId|true|long|云锁ID
|password|true|string|密码
#### 响应数据格式
>application/json;charset=UTF-8
#### 响应数据模板
`{
  "success": false
}` 
#### 响应参数说明
|参数|必选|类型|说明
|:----|:----|:----|:----
|success|true|boolean|false:修改密码失败 true:修改密码成功

### Function updateAuthority(修改云锁用户权限)
#### Interface function
>authority
>修改云锁用户权限
#### Request URL
>(local)http://localhost:8080/iclsi/web/userClock/authority
>(remote)http://17019c8l56.iask.in/web/userClock/authority
#### 提交数据格式
>Content-Type:application/json;charset=utf-8;
#### HTTP请求方式
>POST
#### 请求JSON模板
`{  
  "clockId":1,  
  "userId":4,   
  "authority":1  
}`
#### 请求参数说明

|参数|必选|类型|说明
|:----|:----|:----|:----
|clockId|true|long|云锁ID
|userId|true|long|用户ID
|authority|true|byte|权限标识
#### 响应数据格式
>application/json;charset=UTF-8
#### 响应数据模板
`{
  "success": false
}` 
#### 响应参数说明
|参数|必选|类型|说明
|:----|:----|:----|:----
|success|true|boolean|false:修改云锁用户权限失败 true:修改云锁用户权限成功

### Function deleteUserClock(删除云锁用户)
#### Interface function
>delete
>删除云锁用户
#### Request URL
>(local)http://localhost:8080/iclsi/web/userClock/{clockId}/{userId}/delete
>(remote)http://17019c8l56.iask.in/web/userClock/{clockId}/{userId}/delete
#### HTTP请求方式
>GET
#### 请求模板
`http://localhost:8080/iclsi/web/userClock/1/4/delete`
#### 请求参数说明

|参数|必选|类型|说明
|:----|:----|:----|:----
|clockId|true|long|云锁ID
|userId|true|long|用户ID
#### 响应数据格式
>application/json;charset=UTF-8
#### 响应数据模板
`{
  "success": false
}` 
#### 响应参数说明
|参数|必选|类型|说明
|:----|:----|:----|:----
|success|true|boolean|false:删除云锁用户失败 true:删除云锁用户成功

### Function deleteClock(删除云锁)
#### Interface function
>delete
>删除云锁
#### Request URL
>(local)http://localhost:8080/iclsi/web/userClock/{clockId}/delete
>(remote)http://17019c8l56.iask.in/web/userClock/{clockId}/delete
#### HTTP请求方式
>GET
#### 请求模板
`http://localhost:8080/iclsi/web/userClock/1/delete`
#### 请求参数说明

|参数|必选|类型|说明
|:----|:----|:----|:----
|clockId|true|long|云锁ID
#### 响应数据格式
>application/json;charset=UTF-8
#### 响应数据模板
`{
  "success": false
}` 
#### 响应参数说明
|参数|必选|类型|说明
|:----|:----|:----|:----
|success|true|boolean|false:删除云锁失败 true:删除云锁成功

### Function deleteClockRecord1(删除云锁开关记录1)
#### Interface function
>delete1
>根据clockId删除云锁开关记录
#### Request URL
>(local)http://localhost:8080/iclsi/web/clockRecord/{clockId}/delete1
>(remote)http://17019c8l56.iask.in/web/clockRecord/{clockId}/delete1
#### HTTP请求方式
>GET
#### 请求模板
`http://localhost:8080/iclsi/web/clockRecord/1/delete1`
#### 请求参数说明

|参数|必选|类型|说明
|:----|:----|:----|:----
|clockId|true|long|云锁ID
#### 响应数据格式
>application/json;charset=UTF-8
#### 响应数据模板
`{
  "success": false
}` 
#### 响应参数说明
|参数|必选|类型|说明
|:----|:----|:----|:----
|success|true|boolean|false:删除云锁开关记录失败 true:删除云锁开关记录成功

### Function deleteClockRecord2(删除云锁开关记录2)
#### Interface function
>delete2
>根据clockRecordId删除云锁开关记录
#### Request URL
>(local)http://localhost:8080/iclsi/web/clockRecord/{clockRecordId}/delete2
>(remote)http://17019c8l56.iask.in/web/clockRecord/{clockRecordId}/delete2
#### HTTP请求方式
>GET
#### 请求模板
`http://localhost:8080/iclsi/web/clockRecord/1/delete2`
#### 请求参数说明

|参数|必选|类型|说明
|:----|:----|:----|:----
|clockRecordId|true|long|云锁开关记录表ID
#### 响应数据格式
>application/json;charset=UTF-8
#### 响应数据模板
`{
  "success": false
}` 
#### 响应参数说明
|参数|必选|类型|说明
|:----|:----|:----|:----
|success|true|boolean|false:删除云锁开关记录失败 true:删除云锁开关记录成功


