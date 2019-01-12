

### Java文件

[JsPosedBridge.java](https://github.com/WrBug/JsPosed/blob/master/jsposed/src/main/java/com/wrbug/jsposed/jscall/xposed/JsPosedBridge.java)

### 版本

0.0.2

### 对照表

| js方法 | java方法 | 
| --- | --- | 
| JsPosedBridge.log(Object) | XposedBridge.log(String) | 
| JsPosedBridge.log(Throwable) | XposedBridge.log(Throwable) |  |
| JsPosedBridge.getXposedVersion() | XposedBridge.getXposedVersion() |  
| JsPosedBridge.hookAllMethods(Object, String, Function, Function) | XposedBridge.hookAllMethods(Class, String,callback) |
| JsPosedBridge.hookAllConstructors(Object, Function, Function) | XposedBridge.hookAllConstructors(Class,callback) |  



