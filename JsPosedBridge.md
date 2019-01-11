

### Java文件

[JsPosedBridge.java](https://github.com/WrBug/JsPosed/blob/master/jsposed/src/main/java/com/wrbug/jsposed/jscall/xposed/JsPosedBridge.java)


### 对照表

| js方法 | java方法 | 备注 |
| --- | --- | --- |
| JsPosedBridge.log(Object) | XposedBridge.log(String) | String.valueOf(object) |
| JsPosedBridge.log(Throwable) | XposedBridge.log(Throwable) |  |
| JsPosedBridge.getXposedVersion() | XposedBridge.getXposedVersion() |  |
| JsPosedBridge.hookAllMethods(String hookClass, String methodName, Function beforeCall, Function afterCall) | XposedBridge.hookAllMethods(Class, methodName,callback) |  |
| JsPosedBridge.hookAllConstructors(String hookClass, Function beforeCall, Function afterCall) | XposedBridge.hookAllConstructors(Class,callback) |  |
|  |  |  |


