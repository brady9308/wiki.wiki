# Android Plugin Framework

### PluginDescriptor

- packageName 应用包名
- version 应用版本
- description 应用描述(对应Manifest中application的label属性)
- isStandalone 是否为独立插件
- founction 插件对外公开函数(在Manifest中以`<exported-service android:name="key" android:value="package value"/>`声明)
- framgents 插件对外公开Fragment(在Manifest中以`<exported-framgent android:name="key" android:value="package value"/>`声明)
- providerInfos 插件Manifest声明的provider详情Map
- activityInfos 插件Manifest声明的activity详情Map
- activitys 插件activity IntentFilter信息Map
- services 插件service IntentFilter信息Map
- receivers 插件receiver IntentFilter信息Map

### PluginActivityInfo

- name 包名
- theme 主题
- launchMode 启动模式
- screenOrientation 屏幕方向
- windowSoftInputMode 软键盘模式
- hardwareAccelerated 硬件加速
- immersive 沉浸式
- uiOptions ~~