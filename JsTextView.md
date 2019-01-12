

### Java文件

[JsTextView.java](https://github.com/WrBug/JsPosed/blob/master/jsposed/src/main/java/com/wrbug/jsposed/jscall/view/JsTextView.java)

### 版本

0.0.2


### 对照表


| Js方法 | Java方法 |
| --- | --- |
| JsViewGroup.getText(TextView) | TextView.getText().toString()|
| JsViewGroup.setText(TextView,String,boolean) | TextView.setText(boolean ? Html.fromHtml(String) : String)|
| JsViewGroup.setText(TextView,String) | TextView.setText(String)|
| JsViewGroup.setText(TextView,int) | TextView.setText(int)|
| JsViewGroup.getTextSize(TextView) | TextView.getTextSize()|
| JsViewGroup.setTextSize(TextView,float) | TextView.setTextSize(float)|
| JsViewGroup.setTextColor(TextView,int) | TextView.setTextColor(int)|
| JsViewGroup.setHint(TextView,int) | TextView.setHint(int)|
| JsViewGroup.setHint(TextView,String) | TextView.setHint(String)|
| JsViewGroup.getHint(TextView) | TextView.getHint()|
| JsViewGroup.setInputType(TextView,int) | TextView.setInputType(int)|


