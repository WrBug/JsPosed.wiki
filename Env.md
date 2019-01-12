

### Java文件

[Env.java](https://github.com/WrBug/JsPosed/blob/master/jsposed/src/main/java/com/wrbug/jsposed/jscall/xposed/Env.java)

### 版本

0.0.2

### 对照表

| js方法 | java方法 | 
| --- | --- | 
| Env.packageName() | mParam.packageName | 
| Env.processName() | mParam.processName | 
| Env.classLoader() | mParam.classLoader | 
| Env.appInfo() | mParam.appInfo | 
| Env.isFirstApplication() | mParam.isFirstApplication | 
| Env.sdkInit() | Build.VERSION.SDK_INT | 
| Env.buildVersion(String) | XposedHelpers.getStaticObjectField(Build.VERSION.class, String) | 


