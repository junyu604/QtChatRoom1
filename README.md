本仓库包含三个基于 Qt6 的 C++ 项目，涵盖网络编程、多媒体应用和系统工具开发。

1.本地音乐播放器
功能完善的桌面音乐播放器，支持歌词同步显示

主要功能
播放控制：播放/暂停/停止/上一首/下一首
播放列表管理：支持拖拽添加、右键菜单、双击播放
歌词同步：自动加载 .lrc 歌词文件，实时高亮显示
进度控制：可拖动进度条跳转，防止抖动优化
状态持久化：使用 QSettings 保存窗口位置、音量、播放进度
多格式支持：MP3、WAV、FLAC、M4A
MVC 架构：PlayerCore 封装播放逻辑，界面与业务分离

技术栈
框架: Qt6 Widgets、Qt6 Multimedia
核心类: QMediaPlayer、QAudioOutput、QListWidget
架构: MVC 模式、信号槽机制
文件处理: QFile、QFileInfo、QSettings

2. 网络工具集
集成网络诊断、HTTP 客户端、多线程下载器的综合工具

主要功能：
网络状态检测
获取本机 IP 地址（支持多网卡）
检测网络连通性（HEAD 请求）
HTTP 客户端
获取网页内容和响应头
支持自定义 URL
多线程文件下载器
子线程下载，UI 不卡顿
实时进度显示
支持取消下载
下载历史记录（SQLite 数据库）

技术栈
框架: Qt6 Network、Qt6 SQL
网络: QNetworkAccessManager、QNetworkReply
多线程: QThread、moveToThread
数据库: SQLite、QSqlDatabase、QSqlQuery
并发: 跨线程信号槽通信（QueuedConnection）

3. TCP 多人聊天室
基于 C/S 架构的实时聊天系统，支持群聊和私聊

主要功能
服务端
单线程异步 IO 模型
支持多客户端并发连接
消息路由（群聊/私聊）
用户在线管理（QMap 映射）
客户端
纯代码 UI（无 .ui 文件）
群聊消息广播
私聊功能（@用户名）
状态同步（连接/断开）
消息时间戳

技术栈
框架: Qt6 Network、Qt6 Widgets
网络: QTcpServer、QTcpSocket
协议: 自定义应用层协议（类型|内容|目标）
序列化: QDataStream（自动处理粘包）
构建: CMake

环境要求
Qt: 6.0+
编译器: GCC 9+ / MSVC 2019+
CMake: 3.16+
操作系统: Windows 10+ 