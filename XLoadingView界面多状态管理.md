简单实用的页面状态统一管理 ，加载中、无网络、无数据、出错等状态的随意切换

##使用方法
####1、包裹并替换内容元素
```java
//包裹并替换内容元素：这种方法不一定兼容各种场景，如果不行请用第二种方法
XLoadingView xLoadingView = XLoadingView.wrap(this);

//第二种方法
<com.youth.xframe.widget.loadingview.XLoadingView 
    android:id="@+id/xloading_view"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    app:emptyView="自定义空布局"
    app:errorView="自定义错误布局"
    app:loadingView="自定义加载布局"
    app:noNetworkView="自定义无网络布局">
    
    自定义布局你可以剔出到style中统一引用，方便更新

    这里包裹你的布局文件

</com.youth.xframe.widget.loadingview.XLoadingView>
```
##注意事项
* 在自定义无网络界面和加载失败界面时的“点击重试”按钮，可以不限控件类型，但是必须id引用“android:id="@id/xloading_retry"”

####方法调用
```java
//显示空布局
xLoadingView.showEmpty();
//显示加载中布局
xLoadingView.showLoading();
//显示内容
xLoadingView.showContent();
//显示加载错误布局
xLoadingView.showError();
//显示无网络布局
xLoadingView.showNoNetwork();
//重新加载回调
xLoadingView.setOnRetryClickListener(new View.OnClickListener() {
   @Override
   public void onClick(View v) {
      XToast.success("重新加载");
      xLoadingView.showLoading();
      }
   });
```