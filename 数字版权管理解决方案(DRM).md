数字版权管理解决方案（Digital Rights Management, DRM），通过技术手段加密内容，用来控制带版权作品的使用、更改和分发，保护带版权内容的安全。适用于音乐、电影等带版权的多媒体内容。

目前腾讯云提供两套iOS平台的加密方案：

- 1.基于SampleAES加密的HLS方案
- 2.基于FairPlay加密的HSL方案


## 如何在超级播放中使用腾讯云DRM服务

超级播放器支持直接使用FileId方式播放DRM视频

```
SuperPlayerModel *model = [[SuperPlayerModel alloc] init];
SuperPlayerVideoId *video = [[SuperPlayerVideoId alloc] init];
video.appId = 1253039488;
video.fileId = @"15517827183850370616";
video.playDefinition = @"20";
video.version = FileIdV3; // DRM需要使用V3协议
model.videoId = video;
model.token = token; // 服务端下发的token
model.certificate = fairplay_cer; // FairPlay的certificate，一般是从本地文件读取
```

通过此方式超级播放器内部会自动根据FileId获取您的视频列表，并按照以下顺序去播放您的视频链接: FairPlay加密的HLS -> SampleAES加密的HLS -> 未加密的HLS

## 如何使用TXVodPlayer播放腾讯云DRM加密视频
`TXVodPlayer`不提供FileId方式播放加密视频，您需要自行获取加密文件url。

### 播放FairPlay加密视频
示例代码
```
TXVodPlayer *player = [[TXVodPlayer alloc] init];
TXVodPlayConfig *config = [[TXVodPlayConfig alloc] init];
config.certificate = self.playerModel.certificate;  // FairPlay的certificate，一般是从本地文件读取
config.playerType = PLAYER_AVPLAYER; // 播放器类型选择AVPLAYER
player.token = self.playerModel.token;  // 服务端下发的token
[player startPlay:@"http://fairplay_drm.m3u8"]; // 开始播放
```

### 播放SimpleAES加密视频
示例代码
```
TXVodPlayer *player = [[TXVodPlayer alloc] init];
TXVodPlayConfig *config = [[TXVodPlayConfig alloc] init];
player.token = self.playerModel.token;  // 服务端下发的token
[player startPlay:@"http://simpleaes_drm.m3u8"]; // 开始播放
```
