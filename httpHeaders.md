## HTTP Headers
HTTP Headers通常用于服务器校验播放来源，播放器允许自定义headers。

示例代码
```
config.headers = @{@"Referer": @"www.qq.com"};
[player setConfig:config];
```
