# Android Plugin Framework

## content 插件内容

- PluginDescriptor 插件信息

	- packageName 应用包名
	- version 应用版本
	- description 应用描述(对应Manifest中application的label属性)
	- isStandalone 是否为独立插件
	- founction 插件对外公开函数
	(在Manifest中以`<exported-service android:name="key" android:value="package value"/>`声明)
	- framgents 插件对外公开Fragment
	(在Manifest中以`<exported-framgent android:name="key" android:value="package value"/>`声明)
	- providerInfos 插件Manifest声明的provider详情Map
	- activityInfos 插件Manifest声明的activity详情Map
	- activitys 插件activity IntentFilter信息Map
	- services 插件service IntentFilter信息Map
	- receivers 插件receiver IntentFilter信息Map

- PluginActivityInfo 插件Activity信息

	- name 包名
	- theme 主题
	- launchMode 启动模式
	- screenOrientation 屏幕方向
	- windowSoftInputMode 软键盘模式
	- hardwareAccelerated 硬件加速
	- immersive 沉浸式
	- uiOptions ~~

- PluginProviderInfo 插件Provider信息(等同ProviderInfo)

- PluginReceiverIntent 插件Receiver广播处理

- PluginInterFileter 插件IntentFilter(等同IntentFilter)

- LoadedPlugin 插件加载信息

## core 插件化核心实现

- PluginApplication 插件application初始化
- PluginLoader 插件加载
- PluginLauncher 插件启动

### annotation 注解

- ComponnentContainer 插件View通知
- FragmentContainer 插件Fragment通知

### app TODO:

### lacalservice 插件Service管理

### manager 插件安装管理

- PluginActivityMonitor 插件Activity监听
- PluginCallback 插件回调接口
- PluginCallbackImpl 插件回调实现
- PluginManagerHelper 插件安装帮助
- PluginManagerProvider 跨进程Provider调用实现
- PluginManagerImpl 插件安装具体实现
- PluginStubBinding 插件绑定宿主

### multidex 支持MultiDex Apk

### proxy 反射代理

- MethodDelegate 方法委托(加入beforeInvoke(), afterInvoke())
	- beforeInvoke() `invoke前调用`
	- afterInvoke() `invoke后调用`
- MethodHandler 方法处理
- MethodProxy 方法代理
- ProxyUtil 反射代理工具类

### syatemservice 系统组件支持

- AndroidAppIActivityManager 反射代理使用Activitymanager
- AndroidAppINotificationManager 反射代理使用NotificationManager
- AndroidAppIPackageManager 反射代理使用PackageManager
- AndroidWebkitWebViewFactoryProvider 反射代理使用WebViewFactoryProvider
- AndroidViewLayoutInflater 反射使用LayoutInflater
- AndroidWidgetToast 反射使用Toast

### viewfactory View工厂(代理LayoutInflater.Factory，用于插件View的创建)

- PluginFactoryCompat 版本兼容判断(最低兼容到 Androi 3.0(11)，5.0(21)兼容处理)，LayoutInflater.Factory2代理调用PluginFactoryInterfact
- PluginFactoryInterface 插件View工厂接口(等同Layoutnflater.Factory接口)
- PluginViewFactory 插件View工厂实现(等同FactoryMerger)，实例化PluginFactoryInterfact并初始化PluginViewInflater等全局变量
- PluginViewInflater 插件View解析(等同LayoutInflater)

## util 工具类
- FileUtil 文件
- LogUtil Log
- ManifestReader Manifest读取
- NotificationHelp 通知栏
- PackageVerifyer 包签名验证
- ProcessUtile 进程
- RefInvoker 反射调用
- ResourceUtil 资源