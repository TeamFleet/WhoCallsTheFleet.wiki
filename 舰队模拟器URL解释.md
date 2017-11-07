简单来说是用 [LZ-String](http://pieroxy.net/blog/pages/lz-string/index.html) 来把配置代码压缩。

URI上有2个部分

`i`这一部分是内部ID，如果从外部进来这里可以随便写，但必填。

`d`这一部分是实际数据。
元数据格式是舰载机厨老版本的。
可以在网页版打开控制台，输入
```
LZString.decompressFromEncodedURIComponent('N4IgJghgLhIFwG0kGZkAYA0CCMBWXGAtNgLpbYBMFGl12aAbGTpgHYCuANpxgOzMlm2ACzDyaTMWYNkNYbwzyhGDtwzIBQ4QRaTS5KjUP0mWTVmEVMCAJzUpB6jew1GQtOYSWGWABwKHHENnDF9fdxUuHlMEQXJhFwRfF0DsZAI0l0phd00BMwLYshAACwBHAH1OADd4YgwQVggAWwBTeBBsQgYQBtYAeyh2uBBekCgS1rb4bABfIA')
```
来查看解压缩后的元数据。
函数参数即为URI中`d`这部分内容

元数据是个JSON，第一级看key就知道啥意思。
`data`下是一个大array，第一级是子舰队（第五个[4]为陆航），第二级是舰娘，舰娘数据依次是：`ID`, `[等级, 运（未使用）]`, `[...装备ID]`, `[...改修星级]`, `[...熟练度]`