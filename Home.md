# JSAUIKitCocoa
JSAUIKitCocoa是为使用JavaScript混合Objective-C开发iOS应用提供的MVC框架，以及为部分原生UI组件(如UIView)提供JavaScript快速初始化支持。

## 核心概念
- [MMVVC模式应用架构](https://github.com/JSAppSugar/JSAppSugar/wiki/应用架构)
- [访问JSAppSugar文档了解](https://github.com/JSAppSugar/JSAppSugar/wiki)

## 使用MMVVC模式构建应用程序

我们将用MMVVC模式创建这样一个应用界面

![](https://raw.githubusercontent.com/JSAppSugar/JSAppSugar/master/images/2018/Screen_Shot_20181126_191553.png)

用户进入登录页面时，显示最后一次登录的用户信息，用户修改用户名后，头像中的名称显示当前用户名(真实场景应该会改变头像图片)
### Model:用户管理
```javascript
$class("app.UserManagerModel",{
	$static:{
		lastloginUser:function(){
			return {
				username:"UserA",
				password:"password"
			}
		}
	}
});
```
lastloginUser方法返回最后一次登录的用户信息，即Domain-value Object。

