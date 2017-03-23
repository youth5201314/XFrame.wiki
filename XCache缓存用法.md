#### XCache缓存是修改更新的[ASimpleCache](https://github.com/yangfuhai/ASimpleCache)，在原基础上新增了一些支持和优化了一些代码

----

`首先感谢原作者，如果有什么意见可以联系我！`


## 1、它可以缓存什么东西？
普通的字符串、JsonObject、JsonArray、Bitmap、Drawable、序列化的java对象、byte数据。

## 2、它有什么特色？
* 特色主要是：
 *  1：轻量级，使用简单。
 *  2：可配置，可以配置缓存路径，缓存大小，缓存数量等。
 *  3：可以设置缓存超时时间，缓存超时自动失效，并被删除。
 *  4：支持多进程。

## 3、它在android中可以用在哪些场景？
* 1、替换SharePreference当做配置文件
* 2、可以缓存网络请求数据(缓存请求的网络内容[json]，设置一定时间后自动失效，重新请求新的数据，提高用户体验，减少服务器压力！)
* 3、缓存图片、实体类.....


## 4、如何使用 XCache？

```java
XCache mCache = XCache.get(this);

//添加数据,value可以为不同类型，自己举一反三
mCache.put("key", "value");
//如果超过你设定的时间后，去获取这个key，将返回null
mCache.put("key", "value", 10);//保存10秒
mCache.put("key", "value", ACache.TIME_DAY);//保存一天

//获取数据
String value = mCache.getAsString("key");
JSONObject value = mCache.getAsJSONObject("key");
JSONArray value = mCache.getAsJSONArray("key");
byte[] value = mCache.getAsBinary("key");
Object value = mCache.getAsObject("key");
Bitmap value = mCache.getAsBitmap("key");
Drawable value = mCache.getAsDrawable("key");

```
