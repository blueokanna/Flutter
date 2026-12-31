# Flutter

[English](./README.md)

Flutter 是 Google 开发的开源 UI SDK，用于以同一套 Dart 代码构建移动端、Web 和桌面应用，也可嵌入现有原生应用。框架提供 Material 和 Cupertino 组件、分层渲染与合成，以及开发期间的有状态热重载。原生应用可通过 FFI 和平台通道访问宿主能力。

## 文档与开发

- [安装 Flutter](https://docs.flutter.dev/get-started)
- [框架与应用开发文档](https://docs.flutter.dev)
- [源代码开发指南](./docs/README.md)
- [Engine 编译指南](./docs/engine/contributing/Compiling-the-engine.md)
- [贡献指南](./CONTRIBUTING.md)
- [版本兼容性变更](https://docs.flutter.dev/release/breaking-changes)

## 内存与原生嵌入

长列表使用 `ListView.builder` 或 `SliverList.builder` 按需构建子项。解码器支持缩放时，以目标物理像素设置解码尺寸。根据同屏及相邻内容的实际解码体量配置 `ImageCache.maximumSize` 和 `ImageCache.maximumSizeBytes`。`currentSizeBytes` 估算缓存保留条目的体积，`pendingImageCount` 和 `liveImageCount` 分别反映进行中的请求和仍有监听者的流。
[ImageCache API](https://api.flutter.dev/flutter/painting/ImageCache-class.html)

Android 和 iOS 宿主需要运行多个 Flutter 实例时，可通过 `FlutterEngineGroup` 共享符合条件的引擎资源。各 Engine 运行独立的 Dart isolate。由宿主负责实例的生命周期，并在拥有者退出时释放外部纹理和平台视图。
[多实例嵌入](https://docs.flutter.dev/add-to-app/multiple-flutters)

较大的入站平台消息可将 Engine 已持有的缓冲区直接移交给 Dart，以可写的外部 `ByteData` 供应用读取。VM 计量这块外部内存，并在数据被回收时释放它。编码、序列化和宿主适配层可能另有分配或拷贝。
[平台通道](https://docs.flutter.dev/platform-integration/platform-channels)

在目标设备的 Profile 模式下重复相同负载，分别记录 Dart 堆、外部内存、进程内存和 GPU 分配。对照页面进入、图片解码、路由移除和系统内存压力事件前后的峰值及回落情况。
[DevTools 内存视图](https://docs.flutter.dev/tools/devtools/memory)

## 服务条款

Flutter 工具可能从 Google 服务器下载依赖和构建产物。从源码安装时，工具首次运行会下载用于执行 Flutter CLI 的 Dart SDK。SDK 升级时也可能更新所需产物。下载或使用 Flutter SDK 须遵守 [Google 服务条款](https://policies.google.com/terms)。

源代码许可见 [LICENSE](./LICENSE)，相关专利授权见 [PATENT_GRANT](./PATENT_GRANT)。
