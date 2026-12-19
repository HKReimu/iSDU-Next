# i山大 Next

i山大 Next 是基于 Jetpack Compose 和 Miuix 的非官方 i 山大 Android 客户端，提供课表、图书馆、校车、校园地图和宿舍电量等校园服务。最低支持 Android 9，应用包名为 `cn.sduonline.isdu.miuix`，当前版本为 `4.3.0-miuix.15fixed`（20077）。安装包使用独立签名，可与原版共存，两个客户端各自管理登录状态和设置。

## Windows 桌面版

Windows 桌面版是同一个 Gradle 工程中的桌面模块（`:windows`），模块目录位于 [`app/src/windows/`](app/src/windows)，使用 Compose Multiplatform Desktop 和 JavaFX WebView 复用本项目的业务代码与界面，不依赖 Android SDK。它与 Android 的 `:app` 模块共享根目录的 Gradle Wrapper、`settings.gradle.kts` 和版本目录；运行、构建方式及已知差异见 [Windows 版说明](app/src/windows/README.md)。

源码统一放在 `app/src/` 下：`main/kotlin` 是两个客户端共用的业务源码，`android/kotlin` 是 Android 平台专用实现，`windows/kotlin` 和 `windows/java` 是 Windows 平台专用实现及兼容层；Windows 模块的构建脚本和说明也位于 `app/src/windows/`。

Windows 版保留统一认证登录、课表、日程、图书馆、校园服务等主要界面，并同步了本机课表编辑、`.ics` 课表导入/导出、考试导入课表、八校区天气和动画速率等更新。桌面端文件选择改用系统文件对话框，“添加到系统日历”会生成 `.ics` 并交给默认日历应用，分享 `.ics` 会在资源管理器中定位文件；`.15` 的 Android 桌面长按快捷方式与桌面小组件（含预览、自由缩放与一键固定）仅 Android 提供，Windows 不显示桌面与快捷方式设置并忽略小组件刷新。预测性返回手势仅在 Android 上可用，课表提醒仅在应用运行期间触发。更多差异见 [Windows 版说明](app/src/windows/README.md)。

## 更新日志

历史版本的更新内容见 [CHANGELOG.md](CHANGELOG.md)。

## 使用

- 首页显示教学周、常用服务、今日课程和资讯。网络加载失败时，常用入口仍可点击。
- 进入“校园”，用名称或简介搜索当前账号可用的服务。点右上角的编辑图标可添加、移除首页常用服务（最多 8 个），并通过“已选顺序”卡片的上移/下移按钮调整首页显示顺序，改动在本机即时保存。
- 在“校园 → 校园地图”选择校区，点击“在地图中查看”打开该校区的地图。
- 在“校园 → 宿舍电量”选择“青岛校区”，通过“登录山大 V 卡通”进入校方登录页。登录后返回查询页面，选择楼栋并填写房间号，然后点“查询电量”。
- 课表打开时定位本周，可跟手横滑或点击箭头切换周次。点顶部周数下拉选周或回到本周，点课程/考试色块查看详情、本地编辑或删除，点空白格可直接在该周/星期/节次添加课程或考试（自动预填对应时段，仍可切换为考试并修改时间），点右上角图标可新增本地课程/考试、导入 `.ics`、导出/分享 `.ics` 或恢复教务数据。
- 在“考试安排”点击右上角课表图标可批量导入可解析考试到课表，点击单条卡片可查看详情并选择“导入到课表”或“添加到系统日历”。
- 在“我的 → 主题与外观”切换深浅模式、Monet 取色、减少动态效果、动画速率、预测性返回动效和导航触感。减少动态效果或系统关闭动画时，会停用轮播自动播放并简化切页、翻周和按压动画。
- 已安装原版时，“我的 → 打开原版 i山大”可直接打开原版应用。两个客户端独立运行。
- Android 端可在“我的 → 通用设置 → 长按图标快捷菜单”自定义长按图标菜单，并可在桌面添加“今日课程”“校园天气”两个可自由缩放（`110×50dp` 至 `520×520dp`）的 4×2 小组件；在“我的 → 通用设置 → 桌面与快捷方式”还可一键固定小组件到桌面；Windows 桌面版不提供这些 Android 桌面功能。

## 构建来源和范围

项目基于 i 山大 4.3.0 的 Android 原生重建源码。原版 APK 使用 Flutter AOT，参考安装包的 SHA-256 为 `D666AD1D71C6C660FD8ED27672468801D2B7D68BF7A8107C5A5667FB1BE356D4`。

源码含 Compose 导航、登录和统一认证页面。使用 [Miuix 0.9.5-rc06](https://compose-miuix-ui.github.io/miuix/dokka/index.html) 的 UI、Preference、Symbols 和 Squircle。应用内图标由 `ui/components/AppIcons.kt` 管理。启动和通知矢量图标来自 EducationTraining 与 BookCourseSchedule，见 `SymbolResourceTest.kt` 和应用 assets 内的许可说明。统一认证和外部网站内的样式及图标主要由网站决定。

尚未复刻辅修账户、Excel 课表导入、完整历史成绩和绩点计算器、后台双向系统日历同步、完整纳新管理与消息中心。

统一认证通过校方 WebView 页面进行。登录后在应用私有 SharedPreferences 保存业务令牌、刷新令牌和个人资料，未额外加密。系统 WebView 管理校方登录 Cookie，应用不再将其额外写入偏好设置，升级会移除旧副本。刷新令牌失效后需要重新认证。退出登录清除账号会话、课程缓存和课前提醒。天气数据来自第三方 HTTP 服务，其他域名默认禁用明文流量。

青岛校区的山大 V 卡通查询凭据仅保留在当前宿舍电量页面的会话中，并用于向校方查询剩余电量。

## 开发与验证

项目使用 JDK 25、Gradle 9.9.4、Android SDK 37.2、Build Tools 37.0.0 和 targetSdk 36。配置好 Android SDK 和 JDK 后，从仓库根目录运行以下命令。

```powershell
.\gradlew.bat :app:testDebugUnitTest :app:assembleRelease :app:lintVitalRelease
python .\scripts\audit_ui.py
```

Windows 桌面版不需要 Android SDK，使用 JDK 25 在仓库根目录运行 `.\app\src\windows\build-windows.ps1` 即可构建便携版；构建产物和运行方式见 [Windows 版说明](app/src/windows/README.md)。

Android 发行构建优先使用仓库根目录的 `keystore.properties`，也兼容旧目录中的 `isdu-compose/keystore.properties`。配置包含 `storeFile`、`storePassword`、`keyAlias` 和 `keyPassword`，相对密钥库路径以配置文件所在目录为准。两处均无签名配置时，发行构建生成未签名 APK。源码压缩包不含密钥、签名密码、SDK 和编译缓存。可用 `:app:assembleDebug` 在本机构建带离线预览入口的调试包。

单元和 Robolectric 测试（共 92 项）覆盖数据解析、登录页面、主导航、三键导航/IME 安全区消耗、课表 `HorizontalPager` 换周与同步防抖、本地课表增删改/刷新保留/账号隔离/恢复教务数据、`.ics` 课表导入与导出往返、考试导入课表与冲突并列显示、考试系统日历 Intent 构造与异常回退、动画速率滑块 `0.1×–5.0×` 与预测性返回分级、常用服务排序与隐藏项保留、搜索栏与多行输入框回归、学业规划多学期重复课程号长列表滚动、图书馆座位预约参数校验与房间号兼容、CAS 令牌刷新后 `50001` 复核恢复与跨账号拦截、八校区精确天气解析/接口盒子限流回退/旧设置迁移与渲染预览、深色模式次要按钮高亮/纯文字操作按钮/`ChoiceRow` 选中对勾对比度、桌面长按快捷菜单上限/排序/系统数量适配、桌面小组件状态快照与预览/缩放/固定回归、课程详情弹层关闭动画、校园地图入口、青岛宿舍电量请求与结果解析及提醒排程等。测试截图位于 `app/build/previews`，由 Android 14 的软件渲染测试使用离线样例生成。真机三键/横屏侧边导航栏、真实 IME 与预测性返回手势、系统/第三方日历实际导入保存、高德地图线上渲染，以及使用真实账号登录、验证校方 CAS 会话有效期、配置个人接口盒子密钥查询天气、查询青岛宿舍电量、续借图书、预约座位和提交反馈，仍待实测。

## 致谢

- 山东大学学生在线提供原版 i 山大校园服务。
- compose-miuix-ui 开源社区提供 Miuix 界面组件和图标。 [Miuix 项目](https://github.com/compose-miuix-ui/miuix)
- Dregen-Yor 的项目提供青岛校区宿舍电量查询的接口和楼栋编码参考。 [SDU-QD-Electricity-Query-Script](https://github.com/Dregen-Yor/SDU-QD-Electricity-Query-Script)
