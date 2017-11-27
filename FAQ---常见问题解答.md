## 舰队配置保存到哪里了？

对于Web App，配置保存在浏览器的本地存储空间内。

对于客户端则保存在用户数据目录。客户端版本可通过舰队页面右上角的设置选择配置文件存储位置。

无论何种版本，都提供了导入、导出单独配置和全部配置文件的功能。

## 背景图可以下载到本地吗？

可以！通过App右上角的“图片”按钮可以进入相应设置。

## 我想使用自己的图片当背景，这可以吗？

也可以！通过App右上角的“图片”按钮可以进入相应设置。

## 为什么客户端版本自动更新速度很慢，而且时常更新失败？

目前使用*GitHub Pages*提供的免费空间服务，由于其免费性和国内的连接速度问题，我无法保证提供最佳的更新下载体验。如果更新失败，请关闭程序再打开重试，或选择下载最新版本。

## 我的客户端版本无法打开了！

尝试清空用户目录下的`WhoCallsTheFleet`目录中除`NeDB`目录外的所有文件和目录。

* v0.24.0 及更新版本
  * Windows: `C:\Users\[你的用户名]\AppData\Local\WhoCallsTheFleet\User Data\Default`
  * macOS: `/Users/[你的用户名]/Library/Application Support/WhoCallsTheFleet/User Data/Default`
* v0.24.0 之前版本
  * Windows: `C:\Users\[你的用户名]\AppData\Local\WhoCallsTheFleet`
  * macOS: `/Users/[你的用户名]/Library/Application Support/WhoCallsTheFleet`