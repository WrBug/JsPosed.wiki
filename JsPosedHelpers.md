

### Java文件

[JsPosedHelpers.java](https://github.com/WrBug/JsPosed/blob/master/jsposed/src/main/java/com/wrbug/jsposed/jscall/xposed/JsPosedHelpers.java)


### 对照表


| Js方法 | Java方法 |
| --- | --- |
| JsPosedHelpers.findClass(String, ClassLoader) | XposedHelpers.findClassIfExists(String, ClassLoader)|
| JsPosedHelpers.getObjectField(Object, String) | XposedHelpers.getObjectField(Object, String) |
| JsPosedHelpers.newInstance(String, Object[]) | Constructor.newInstance(Object[]) |
| JsPosedHelpers.newInstance(String, Object[], Object[]) | Constructor.newInstance(Object[]) |
| JsPosedHelpers.callMethod(Object, String, Object[]) | XposedHelpers.callMethod(Object, String, Object[] |
| JsPosedHelpers.callMethod(Object, String, Object[], Object[]) | XposedHelpers.callMethod(Object, String, Class[], Object[]) |
| JsPosedHelpers.findMethodBestMatch(Class<?>, String, Object[]) | XposedHelpers.findMethodBestMatch(Class<?>, String, Object[])|
| JsPosedHelpers.findMethodBestMatch(Class<?>, String, Object[], Object[]) | XposedHelpers.findMethodBestMatch(Class<?>, String, Class[], Object[]) |
| JsPosedHelpers.findField(Class<?>, String) | XposedHelpers..findFieldIfExists(Class<?>, String) |
| JsPosedHelpers.findFirstFieldByExactType(Class<?>, Class<?>) | XposedHelpers.findFirstFieldByExactType(Class<?>, Class<?>) |
| JsPosedHelpers.findAndHookMethod(Class<?>, String, Object[], Function, Function) | XposedHelpers.findAndHookMethod(Class<?>, String, callback) |
| JsPosedHelpers.findAndHookMethod(String, String, Object[], Function, Function) | XposedHelpers.findAndHookMethod(String,ClassLoader, String, callback) |
| JsPosedHelpers.findAndHookMethod(String, ClassLoader, String methodName, Object[], Function, Function) | XposedHelpers.findAndHookMethod(String,ClassLoader, String, callback) |
| JsPosedHelpers.findMethodExact(Class<?>, String, Object[]) | XposedHelpers.findMethodExactIfExists(Class<?>, String, Object[]) |
| JsPosedHelpers.findMethodExact(String, ClassLoader, String, Object...) | XposedHelpers.findMethodExactIfExists(String, ClassLoader, String, Object...) |
| JsPosedHelpers.findMethodBestMatch(Class<?>, String, Class<?>...) | XposedHelpers.findMethodBestMatch(Class<?>, String, Class<?>...) |





