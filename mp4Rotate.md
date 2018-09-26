## MP4自动旋转

mp4文件中包含旋转信息，播放器默认读取改值并应用到画面中。

### 旋转值获取

监听`PLAY_EVT_CHANGE_ROTATION`事件，在EVT_PARAM1中有旋转角度
```
-(void) onPlayEvent:(TXVodPlayer *)player event:(int)EvtID withParam:(NSDictionary*)param
{
    if (EvtID == PLAY_EVT_CHANGE_ROTATION) {
        NSLog(@"旋转角度 %@", param[EVT_PARAM1]);
    }
}
```

### 关闭自动旋转

关闭自动旋转设置 config.autoRotate = NO