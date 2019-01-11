## 扩展Js方法

内置的方法无法满足开发要求，开发者可以自定义更多Js方法，也欢迎将更多常用的方法提供给我们

#### 创建Java类
新建一个java类，继承 **JavaMethod** ，实现 getName() 方法，该值为Js调用的头，如上面js代码里的 **JsView** , **JsPosedHelpers** , 新增 **public** 方法。如：
 
 ```
 public class Test extends JavaMethod {
    public Test(JsPosedExecutor jsPosedExecutor, XC_LoadPackage.LoadPackageParam param) {
        super(jsPosedExecutor, param);
    }

    @Override
    public String getName() {
        //需保证唯一
        return "Test";
    }

    public void test(String str) {
        System.out.println(str);
    }


    public int test(int num) {
        return num * num;
    }
}

 ```

#### 添加映射

``` java
    @Override
    public void handleLoadPackage(XC_LoadPackage.LoadPackageParam lpparam) {
        JsPosedExecutor executor = JsPosedExecutor.init(lpparam, jsContent, debug);
        //添加 java方法
        executor.addJavaMethod(new Test());
        executor.run(fun);
    }
```

#### js调用

```
function start(){
    var num = Test.test(5);
    Test.test('JsPosedTest : '+num);
}

```
