欢迎使用腾讯直播Flutter插件！

### 插件除了由Fluttify生成的原生接口绑定外，主要分为6个文件
- `cloud_video.widget.dart`: CloudVideo是主要的负责显示内容的widget，推流的预览和拉流的播放都由此widget渲染。
- `cloud_video_controller.dart`: CloudVideo在原生端对应的实例，在插件中作用不多，目前只负责提供原生端对应的渲染容器。
- `enums.dart`: 存放所有的枚举类。
- `live_player.dart`: 负责拉流的所有功能。
- `live_pusher.dart`: 负责推流的所有功能。
- `tencent_live.dart`: 负责初始化等全局功能。