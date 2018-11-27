## 从指定时间点回看

当用户播放某个视频，App希望从上次观看的时间点重新开始，而不是起始位置。实现这一功能有两种方法。

1. 等待收到play prepared消息，再调用seek方法。
2. 在播放前设置TXVodPlayer的startTime。（5.3以后开始支持）

推荐使用方法2，可以减少用户的等待时间。seek操作需要一定的时间，并且用户可能会看到画面跳动。

## 使用方法

[SuperPlayerView](https://github.com/tencentyun/SuperPlayer/blob/master/SuperPlayer/SuperPlayerView.h)已经增加startTime方法，在播放前设置起始时间即可。

