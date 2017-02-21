简单的加载等待对话框

##使用方法
```java
//显示默认对话框
XLoadingDialog.with(this).show();
//显示不可手动取消的对话框
XLoadingDialog.with(this).setCanceled(false).show();
//显示自定义消息的对话框
XLoadingDialog.with(this).setMessage("我正在加载中...").show();
//取消显示的对话框
XLoadingDialog.with(this).dismiss();
```