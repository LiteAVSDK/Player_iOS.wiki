## HTTP Headers
HTTP Headers通常用于服务器校验播放来源，播放器允许自定义headers。

设置headers需要通过SuperPlayerViewConfig来实现
示例代码
```
player.playerConfig.header = @{@"Referer": @"www.qq.com"};
```
