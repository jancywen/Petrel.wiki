### 集成
```  
pod 'URLNavigator' 
```
### 应用
1. 创建`NavigationMap`文件
2. 将视图注册到URL模式
```
navigator.register("petrel://douban") { url, values, context in
    return DouBanViewController()
}
```
3. 在`didFinishLaunchingWithOptions`方法中初始化
```
URLNavigationMap.initialize(navigator: navigator)
```
4. 跳转
```
navigator.push("petrel://douban")
```

### 源码解析
注册过程就是通俗的说就是将控制器工厂(`ViewControllerFactory`)以URL为key存到字典(`viewControllerFactories`)中，
跳转过程 先用`URLMatcher`解析URL，然后映射控制器工厂，生成控制器，跳转并返回控制器

