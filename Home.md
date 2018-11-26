# JSAUIKitCocoa
JSAUIKitCocoa是为使用JavaScript混合Objective-C开发iOS应用提供的MVC框架，以及为部分原生UI组件(如UIView)提供JavaScript快速初始化支持。

## 核心概念
- [MMVVC模式应用架构](https://github.com/JSAppSugar/JSAppSugar/wiki/应用架构)
- [访问JSAppSugar文档了解](https://github.com/JSAppSugar/JSAppSugar/wiki)

## 使用MMVVC模式构建混合编程应用程序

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

### ModelView:用户头像
```javascript
$class("app.AvatarView",{
	$init : function(param){
		this.textView = $new("UILabel","initWithJSAParam:",{
			fontSize:12,
			textColor:"#FFFFFF",
			textAlignment:"center"
		});
		var avatarView = $new("MyRelativeLayout","initWithJSAParam:",Object.assign(param,{
			backgroundColor:"#03A9F4",
			subviews:[
			{
				view:this.textView,
				leftPos:5,
				topPos:5,
				rightPos:5,
				bottomPos:5,
			}
			]
		}));
		//这里是一个小技巧，将一个非OC代理对象转换为OC代理对象，以便该对象传递到OC系统时转换为OC对象
		this.$this = avatarView.$this;
	},
	setName:function(name){
		name = name.trim();
		if(name == ""){
			name = "Unknown";
		}
		this.textView.invoke("setText:",name);
	}
});
```
用户头像是一个ModelView，即和业务逻辑相关的View，这个View将显示用户头像，并可以重新设置用户名(setName方法),setName方法在此DEMO实现中只是将头像中的文本设置为新的名字，真实业务场景可以调用Model层方法获取用户名对应的图片，然后修改头像图片。相比ViewMode的Data-Bind，ModelView可以包含更加复杂的显示转换逻辑。同时这个ModelView可以复用到任何需要展示用户头像的地方。

**使用OC编写ModelView**
如果这个ModelView的显示逻辑更为复杂，如处理复杂动画显示，则这个ModelView可直接使用OC编写，即编写一个UIView的继承类，在这个例子中，AvatarView实际是一个MyRelativeLayout(MyLayout框架中的相对布局UIView)对象，AvatarView使用JS脚本编写显示业务逻辑，在MyRelativeLayout中放入了一个UILabel以显示用户名文本。