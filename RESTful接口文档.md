# highdsa RESTful接口文档

## 1. 测试是否登录

* 接口功能：测试是否登录
* HTTP方法：`不限`
* 请求URL：`/app/v1/hello`
* 请求参数：无

* 返回结果示例
```
true
```
* 说明
> 成功返回true,未登录返回false


------------

## 2. 使用用户名和密码登录

* 接口功能：登录
* HTTP方法：`不限`
* 请求URL：`/app/v1/login/username`
* 请求参数：

 |  参数名称 | 参数类型  | 默认值  | 说明  |
 | ------------ | ------------ | ------------ | ------------ |
 |  username | String  |  - |  用户名（不含中文，与用户昵称区别开） |
 |  password |  String | -  |  密码 |

* 返回结果示例
```
{
    "success": true,
    "message": {
        "data": {
            "mobi": "18626422426",
            "id": 1000,
            "logo_url": "https://image.husen.com/sys/v1/user/1000",
            "email": "1123767053@qq.com",
            "username": "天哥"
        },
        "token": "269e4ce1-7f29-475b-a807-0d397885ac36"
    }
}
```
* 说明
```
成功success为true,message为相应信息
失败success为false,message为相应信息
```

------------

## 3. 使用手机和密码登录

* 接口功能：登录
* HTTP方法：`不限`
* 请求URL：`/app/v1/login/phone`
* 请求参数：

 |  参数名称 | 参数类型  | 默认值  | 说明  |
 | ------------ | ------------ | ------------ | ------------ |
 |  phone | String  |  - |  手机号(不含86等国家编码) |
 |  password|  String | -  |  密码 |

* 返回结果示例
```
{
    "success": true,
    "message": {
        "data": {
            "mobi": "18626422426",
            "id": 1000,
            "logo_url": "https://image.husen.com/sys/v1/user/1000",
            "email": "1123767053@qq.com",
            "username": "天哥"
        },
        "token": "269e4ce1-7f29-475b-a807-0d397885ac36"
    }
}
```
* 说明
```
成功success为true,message为相应信息
失败success为false,message为相应信息
```


------------

## 4. 使用邮箱和密码登录

* 接口功能：登录
* HTTP方法：`POST`
* 请求URL：`/app/v1/login/email`
* 请求参数：

 |  参数名称 | 参数类型  | 默认值  | 说明  |
 | ------------ | ------------ | ------------ | ------------ |
 |  email| String  |  - |  邮箱地址 |
 |  password|  String | -  |  密码 |

* 返回结果示例
```
{
    "success": true,
    "message": {
        "data": {
            "mobi": "18626422426",
            "id": 1000,
            "logo_url": "https://image.husen.com/sys/v1/user/1000",
            "email": "1123767053@qq.com",
            "username": "天哥"
        },
        "token": "269e4ce1-7f29-475b-a807-0d397885ac36"
    }
}
```
* 说明
```
成功success为true,message为相应信息
失败success为false,message为相应信息
```


------------

## 4. 退出登录

* 接口功能：退出登录，清除会话缓存和持久化
* HTTP方法：`POST`
* 请求URL：`/app/v1/logout`
* 请求参数：无

* 返回结果示例
```
{
    "success": true,
    "message": "退出登录成功"
}
```
* 说明
```
成功success为true,message为相应信息
失败success为false,message为相应信息
```


------------

## 注册

## 发送验证码