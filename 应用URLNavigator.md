### 集成
`  pod 'URLNavigator'`
### 应用
1. 创建NavigationMap文件
2. 将视图注册到URL模式

navigator.register("petrel://douban") { url, values, context in
            return DouBanViewController()
        }

3. 在`didFinishLaunchingWithOptions`方法中初始化

    '''
    URLNavigationMap.initialize(navigator: navigator)
    '''

4. 跳转
navigator.push("petrel://douban")


### 源码解析
注册过程就是通俗的说就是将控制器工厂以URL为key存到字典中，
跳转过程 解析URL，库中用的是URLMatcher ；获得控制器，跳转