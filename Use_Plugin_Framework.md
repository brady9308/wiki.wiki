#Plugin Framework 的使用

## 宿主应用

### 1. 在application，初始化PluginCore
- 自定义Application
	- 重写attachBaseContext()，添加`PluginLoader.initLoader(this);`
	- 重写getBaseContext()，返回`PluginLoader.fixBaseContextForReceiver(super.getBaseContext());`

- 使用PluginCore的application，Manifest指定为com.plugin.core.PluginApplication

### 2. 加载插件应用