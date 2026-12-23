# 圣诞奇境 · 3D Christmas Wonderland 🎄

一棵可以走进去的 3D 圣诞树，由 Three.js 实时渲染，浏览器直接打开。

## 🌐 在线打开

**<https://1234qqqh.github.io/christmas-wonderland/>**

手机 / 电脑浏览器均可（Chrome / Edge / Safari）。摄像头手势需要允许摄像头权限，首次约需下载 20MB 手势模型。

## ✨ 这一版有什么

- 🎁 **礼物集**：8 张 Blender 渲染的圣诞礼物——红丝绒、松林绿、冰晶蓝、樱粉、鎏金、白霜、星夜紫、礼物山；画廊、树上悬浮相框、3D 爱心墙、雪橇航线全部同步。
- 🎵 **7 首圣诞颂歌**：Jingle Bells / We Wish You a Merry Christmas / Deck the Halls / Joy to the World / Hark! The Herald Angels Sing / O Christmas Tree / Silent Night，WebAudio 编曲循环，进入后自动播放（按 B 开关）。
- 📷 **摄像头手势**：进入后自动请求摄像头，12 种手势互动（张掌、握拳、剪刀手、OK、双手合十……）；按 C 开关；关闭后不再自动开启。
- ❄️ 极光、冰晶宫殿、雪橇、3D 礼物爱心墙、烟花、7 首颂歌与 5 种树装……

## 📦 关于这个仓库

基于原作者 [@oxomkbk/3D-Christmas-Tree](https://github.com/oxomkbk/3D-Christmas-Tree)（MIT）的 3D 圣诞奇境改造。为了让国内加载手势模型更快，`src/gestures.js` 会从 npmmirror（MediaPipe wasm）与 gh-proxy.com（hand_landmarker.task）加载缓存资源，并回退到本站文件。

该仓库 `main` 分支直接托管构建产物（GitHub Pages）。
