实现简单漂亮的吐司，这个工具集成修改于[GrenderG/Toasty](https://github.com/GrenderG/Toasty)，你也可以用原作者的。

## 使用方法
```java

XToast.error("错误的吐司！");
           
XToast.success("成功的吐司！");

XToast.warning("警告的吐司！");

XToast.info("信息提示的吐司！");

XToast.normal("默认的吐司！");
//自定义默认状态的图标
XToast.normal("success！！", XOutdatedUtils.getDrawable(R.mipmap.currerror));
//自定义吐司的图标、颜色、显示时间           
XToast.custom("自定义！！！",R.mipmap.error2, Color.RED,Color.WHITE, Toast.LENGTH_SHORT);
              
```
