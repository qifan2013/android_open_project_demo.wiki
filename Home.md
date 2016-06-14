1.android-Ultra-Pull-to-Refresh
下拉刷新，第一个项目已经停止维护了，并且使用起来相对复杂，定制性也差。这个是替代和改良方案。这个继承于 ViewGroup 可以包含任何 View。功能甚至比 SwipeRefreshLayout 强大。使用起来非常简单。良好的设计，如果你想定制自己的 UI 样式，非常简单，就像给 ListView 加一个 Header View 那么简单。支持 API LEVEL >= 8
项目地址：https://github.com/liaohuqiu/android-Ultra-Pull-To-Refresh
原理剖析文档：android-Ultra-Pull-to-Refresh
Demo 地址：https://raw.githubusercontent.com/liaohuqiu/android-Ultra-Pull-To-Refresh/master/ptr-demo.apk


http://srain-github.qiniudn.com/ultra-ptr/release-to-refresh.gif
http://srain-github.qiniudn.com/ultra-ptr/auto-refresh.gif
http://srain-github.qiniudn.com/ultra-ptr/store-house-string-array.gif

2.Android-PullToRefreshRecyclerView
支持下拉刷新的RecyclerView，同时支持滑动到底部自动加载数据、给RecyclerView添加Header。并且不更改原有RecyclerView的逻辑。

项目地址：https://github.com/HomHomLin/Android-PullToRefreshRecyclerView 
Demo地址：https://github.com/HomHomLin/Android-PullToRefreshRecyclerView/blob/master/sample.apk

3.TabbedCoordinatorLayout
git地址：https://github.com/vitovalov/TabbedCoordinatorLayout
预览:


4.FlycoSystemBar
git地址：https://github.com/H07000223/FlycoSystemBar
预览:


5.RecyclerViewManager
git地址：https://github.com/Syehunter/RecyclerViewManager
预览:
 

6.BGARefreshLayout-Android
git地址：https://github.com/bingoogolapple/BGARefreshLayout-Android
预览:


7.项目名：GoodView
git地址：https://github.com/venshine/GoodView
预览:


7. PinnedHeaderExpandableListView
首先它是一个 ExpandableListView，但是它的头部可以固定，其次，在它的上面还有一个头部可以来回伸缩
项目地址：https://github.com/singwhatiwanna/PinnedHeaderExpandableListView

APP 示例：百度手机卫士垃圾清理界面

8. StickyListHeaders
GroupName 滑动到顶端时会固定不动直到另外一个 GroupName 到达顶端的 ExpandListView，支持快速滑动，支持 Android2.3 及以上
项目地址：https://github.com/emilsjolander/StickyListHeaders

APP 示例：Android 4.0 联系人

9. pinned-section-listview
GroupName 滑动到顶端时会固定不动直到另外一个 GroupName 到达顶端的 ExpandListView
项目地址：https://github.com/beworker/pinned-section-listview



10.ListBuddies
自动滚动的双列 ListView ，两个 ListView 滚动速度不一致，有视差效果
项目地址：https://github.com/jpardogo/ListBuddies
Demo 地址：https://play.google.com/store/apps/details?id=com.jpardogo.android.listbuddies


11.SwipeMenuListView
针对 ListView item 的侧滑菜单
项目地址：https://github.com/baoyongzhang/SwipeMenuListView

APP 示例：手机 QQV5.0

12.PagingListView
分页加载的 ListView。当滑动到 ListView 底部最后一个元素时，显示一个进度行，然后加载下一页数据，并显示。
项目地址：https://github.com/nicolasjafelle/PagingListView

13.PullZoomView
支持下拉时 HeaderView 缩放的 ListView、ScrollView
项目地址：https://github.com/Frank-Zhu/PullZoomView


14.WaterDropListView
模仿 iOS 下拉刷新“水滴”效果，支持下拉刷新和上拉加载
项目地址：https://github.com/THEONE10211024/WaterDropListView


15.CanRefresh 可适配所有视图的下拉刷新上拉加载，并支持各种风格
项目地址：https://github.com/canyinghao/CanRefresh
效果图：



16.ConvenientBanner
通用的广告栏控件，让你轻松实现广告头效果。支持无限循环，可以设置自动翻页和时间(而且非常智能，手指触碰则暂停翻页，离开自动开始翻页。你也可以设置在界面onPause的时候不进行自动翻页，onResume之后继续自动翻页)，并且提供多种翻页特效。 对比其他广告栏控件，大多都需要对源码进行改动才能加载网络图片，或者帮你集成不是你所需要的图片缓存库。而这个库能让有代码洁癖的你欢喜，不需要对库源码进行修改你就可以使用任何你喜欢的网络图片库进行配合。 项目地址：https://github.com/saiwu-bigkoo/Android-ConvenientBanner



17.Android-DirectionalViewPager
支持横向和纵向(垂直)的 ViewPager
项目地址：https://github.com/JakeWharton/Android-DirectionalViewPager
Demo 地址：https://market.android.com/details?id=com.directionalviewpager.sample

18.AndroidTouchGallery
支持双击或双指缩放的 Gallery(用 ViewPager 实现)，相比下面的 PhotoView，在被放大后依然能滑到下一个 item，并且支持直接从 url 和文件中获取图片，
项目地址：https://github.com/Dreddik/AndroidTouchGallery
Demo 地址：https://github.com/Trinea/TrineaDownload/blob/master/touch-gallery-demo.apk?raw=true
APP 示例：类似微信中查看聊天记录图片时可双击放大，并且放大情况下能正常左右滑动到前后图片

19.DraggableGridView
Item 可拖动交换位置的 GridView，实际是自己继承 ViewGroup 实现，类似桌面的单屏效果，可屏幕自动上下滚动进行 Item 移动交换，多屏效果见下面 PagedDragDropGrid
项目地址：https://github.com/thquinn/DraggableGridView
Demo 地址：https://github.com/thquinn/DraggableGridView/blob/master/bin/DraggableGridViewSample.apk?raw=true
也可自定义item的宽高和每行的个数，同时修改了交换逻辑，当移动到另一个item时就进行交换，并删除滚动逻辑。
项目地址：DraggableGridView
效果图：


20.android-gif-drawable
支持 gif 显示的 view，用 jni 实现的，编译生成 so 库后直接 xml 定义 view 即可，而且本身不依赖于其他开源项目所以相对下面的 ImageViewEx 简单的多
项目地址：https://github.com/koral--/android-gif-drawable

21.android-square-progressbar
在图片周围显示进度
项目地址：https://github.com/mrwonderman/android-square-progressbar
Demo 地址：https://play.google.com/store/apps/details?id=net.yscs.android.square_progressbar_example
效果图：
APP 示例：square

22.GoogleProgressBar
类似 google 多个圆形卡片翻转的 progressBar
项目地址：https://github.com/jpardogo/GoogleProgressBar
效果图：

23.Android-SpinKit
Android加载动画库
项目地址：https://github.com/ybq/Android-SpinKit
效果图：



24.FloatingActionButton
一个类似 Android 版 Google+浮动功能按钮的控件，可以响应 ListView 的滚动事件。当列表向上滚动的时候会自动显示，向下滚动的时候自动隐藏。
项目地址：https://github.com/makovkastar/FloatingActionButton
Demo 地址：https://github.com/makovkastar/FloatingActionButton/tree/master/


25.JumpingBeans
文字像 Mexican beans 一样跳动
项目地址：https://github.com/frakbot/JumpingBeans
Demo 地址：http://play.google.com/store/apps/details?id=net.frakbot.jumpingbeans.demo


26.ToggleButton
状态切换的 Button，类似 iOS，用 View 实现
项目地址：https://github.com/zcweng/ToggleButton



27.ParallaxScrollView
支持视差滚动的 ScrollView ，背景图片的滚动速度小于 ScrollView 中子控件的滚动速度
项目地址：https://github.com/chrisjenx/ParallaxScrollView
Demo 地址：http://cloud.github.com/downloads/chrisjenx/ParallaxScrollView/ParallaxScrollViewDemo-v1.0.5.apk

28.OverScrollView
有弹性的 ScrollView，实现了当手指滑动到 ScrollView 的顶部、底部时，可以继续的向上、向下拉伸。当释放手指的时候，向上、下回弹
项目地址：https://github.com/EverythingMe/OverScrollView

29.项目名：PopupBubble
git地址：https://github.com/webianks/PopupBubble
预览:


30.项目名：ARVExpandableGridLayout
git地址：https://github.com/h6ah4i/ARVExpandableGridLayout
预览:


31.SectionedExpandableGridRecyclerView
git地址：https://github.com/bpncool/SectionedExpandableGridRecyclerView
预览:
 

32.项目名：MaterialTransitions
git地址：https://github.com/toddway/MaterialTransitions
预览:



33.项目名：StickyHeaders
git地址：https://github.com/ShamylZakariya/StickyHeaders
预览:
 

android-calendar-card

34.项目地址：https://github.com/kenumir/android-calendar-card
Demo 地址：https://play.google.com/store/apps/details?id=com.wt.calendarcardsample


35.Android ViewBadger
为其他 View 添加角标（消息圆点）等
项目地址：https://github.com/jgilfelt/android-viewbadger
Demo 地址：https://github.com/Trinea/TrineaDownload/blob/master/android-viewbadger.apk?raw=true

36.SwipeBackLayout
左右或向上滑动返回的 Activity
项目地址：https://github.com/Issacw0ng/SwipeBackLayout
Demo 地址：https://play.google.com/store/apps/details?id=me.imid.swipebacklayout.demo
APP 示例：知乎
 
37.ParallaxBackLayout
视差滑动返回的 Activity 项目地址：https://github.com/anzewei/ParallaxBackLayout
Demo 地址：https://github.com/anzewei/ParallaxBackLayout/blob/master/ext/demo.apk?raw=true


AndroidLoadingAnimation
多种android加载动画
项目地址：https://github.com/guohuanwen/AndroidLoadingAnimation
效果图：

38.EdgeEffectOverride
改变 ScrollView, ListView, ExpandableListView, GridView, ViewPager 等滚动控件滚动到边缘的颜色效果
项目地址：https://github.com/AndroidAlliance/EdgeEffectOverride

39.DynamicCardLayout
在 Android 中实现的类似 Windows8 的瓷片布局
项目地址：https://github.com/dodola/DynamicCardLayout


 40.MaterialRangeBar
可以选择一个范围内的值而不是单个值的 SeekBar，RangeBar 的 Material Design 风格适配
项目地址：https://github.com/oli107/material-range-bar
效果图：
  

41.MaterialList
Material Design 风格的 CardView
项目地址：https://github.com/dexafree/MaterialList
Demo 地址：https://play.google.com/store/apps/details?id=com.dexafree.materiallistviewexample


 42.ExplosionField
git地址：https://github.com/tyrantgit/ExplosionField
预览:


43.A-MusicView
git地址：https://github.com/north2014/A-MusicView
预览:


44.项目名：okhttp
git地址：https://github.com/square/okhttp
预览:
无 
项目名：OkHttpUtils
git地址：https://github.com/jeasonlzy0216/OkHttpUtils
预览:


45.项目名：MultiThreadDownload
git地址：https://github.com/Aspsine/MultiThreadDownload
预览:


46.fab-speed-dial
git地址：https://github.com/yavski/fab-speed-dial
预览:


47.项目名：SwipeBackLayout
git地址：https://github.com/ikew0ng/SwipeBackLayout
预览:


48.项目名：FAB-Loading
git地址：https://github.com/SaeedMasoumi/FAB-Loading
预览:


49.项目名：OhMyBiliBili
git地址: https://github.com/HotBitmapGG/OhMyBiliBili
项目名：SimplifyReader
git地址:https://github.com/SkillCollege/SimplifyReader
项目名：popular-movies-app
git地址：https://github.com/DmitryMalkovich/popular-movies-app
https://github.com/ddwhan0123/Useful-Open-Source-Android
https://github.com/qyxxjd/MultipleStatusView
一个支持多种状态的自定义View,可以方便的切换到：加载中视图、错误视图、空数据视图、网络异常视图、内容视图。

50.CityPicker
git地址：https://github.com/zaaach/CityPicker
预览:
 

51.xUtils
基于 Afinal，包含 DbUtils、ViewUtils、HttpUtils、BitmapUtils 四大模块，可用于快速开发
项目地址：https://github.com/wyouflf/xUtils
原理剖析文档：xUtils

Afinal
Afinal 是一个 android 的 ioc，orm 框架，内置了四大模块功能：FinalAcitivity,FinalBitmap,FinalDb,FinalHttp。通过 finalActivity，我们可以通过注解的方式进行绑定 ui 和事件。通过 finalBitmap，我们可以方便的加载 bitmap 图片，而无需考虑 oom 等问题。通过 finalDB 模块，我们一行代码就可以对 android 的 sqlite 数据库进行增删改查。通过 FinalHttp 模块，我们可以以 ajax 形式请求 http 数据
项目地址：https://github.com/yangfuhai/afinal
官网网址：http://www.afinal.org

52.VDPlayerSDK
最容易集成的开源播放器组件，支持直播，支持软硬解切换，支持清晰度切换
项目地址：https://github.com/SinaVDDeveloper/
Demo 地址：https://github.com/SinaVDDeveloper/demo
文档介绍：https://github.com/SinaVDDeveloper/sinavideo_playersdk
特点：
(1) 使用自定义控件方式提供播放器UI，不需要视频相关知识，能编写android应用就能使用
(2) 软硬解切换、点播直播支持
(3) 解码内核小于4M，更方便集成到非专业视频app中
(4) 修正一些vitaimio的问题，比如m3u8可以拖动等等

53.BlurEffectForAndroidDesign
图片模糊效果
项目地址：https://github.com/PomepuyN/BlurEffectForAndroidDesign


1.appiconsizes
用于生成各个分辨率的图片
项目地址：http://www.appiconsizes.com/
 2.AndroidUtiles
 集合了所有常用的安卓工具类 项目地址：https://github.com/l123456789jy/Lazy
 3.Tencent APT
APT 是腾讯开源的一个 Android 平台高效性能测试组件，提供丰富实用的功能，适用于开发自测、定位性能瓶颈；测试人员完成性能基准测试、竞品对比测试
项目地址：https://github.com/stormzhang/APT
 4.Emmagee
网易开源的性能测试工具，包括 CPU、内存、网络流量、启动时间、电池状态等
项目地址：https://github.com/NetEase/Emmagee

翻译,资料:
项目名：AndroidNote
git地址：https://github.com/GcsSloop/AndroidNote
解释：
安卓学习笔记
项目名：AndroidLibs
git地址：https://github.com/XXApple/AndroidLibs
解释：
正在成为史上最全分类 Android 开源代码大全~~~~ http://www.androidcat.com/
项目名：awesome-android
git地址：https://github.com/snowdream/awesome-android
解释：
android libs from github or other websites http://snowdream.github.io/awesome-android
项目名：awesome-deep-learning-papers
git地址：https://github.com/terryum/awesome-deep-learning-papers
解释：
Most Cited Deep Learning Papers
项目名：material-design-dimens
git地址：https://github.com/DmitryMalkovich/material-design-dimens
解释：
Default colors and dimens per Material Design guidelines and Android Design guidelines inside one library.
项目名：open-source-android-apps
git地址：https://github.com/pcqpcq/open-source-android-apps
解释：
Open-Source Android Apps
项目名：Android-Best-Practices
git地址：https://github.com/tianzhijiexian/Android-Best-Practices
解释：
Android最佳实践示例
项目名：awesome-android
git地址：https://github.com/JStumpp/awesome-android
解释：
A curated list of awesome Android packages and resources.
项目名：android-training-course-in-chinese
git地址：https://github.com/kesenhoo/android-training-course-in-chinese
解释：
Android官方培训课程中文版
项目名：AndroidNote
git地址：https://github.com/CharonChui/AndroidNote
解释：
Android study notes.
项目名：free-programming-books-zh_CN
git地址：https://github.com/justjavac/free-programming-books-zh_CN
解释：
免费的编程中文书籍索引
项目名：Coder-Knowledge-Graph
git地址：https://github.com/wxyyxc1992/Coder-Knowledge-Graph
解释：
Knowledge Graph For Coder
项目名：InterviewQuestion
git地址：https://github.com/leerduo/InterviewQuestion
解释：
整理的常见的问题
项目名：TimLiu-Android
git地址：https://github.com/Tim9Liu9/TimLiu-Android
解释：
Android开源项目及库
项目名：androidstudio-plugins
git地址：https://github.com/dreamlivemeng/androidstudio-plugins
解释：
AndroidStudio 优秀插件汇总
项目名：awesome-android-libraries
git地址：https://github.com/wasabeef/awesome-android-libraries
解释：
This is an alphabetical list of libraries for Android development, the majority being actively maintained.
项目名：git-recipes
git地址：https://github.com/geeeeeeeeek/git-recipes
解释：
高质量的Git中文教程，来自国外社区的优秀文章和个人实践
项目名：understand-plugin-framework
git地址：https://github.com/tiann/understand-plugin-framework
解释：
demos to help understand plugin framwrok
项目名：AndroidArchitectureCollection
git地址：https://github.com/CameloeAnthony/AndroidArchitectureCollection
解释：
安卓架构文章合集（a collection of android Architecture）
项目名：Gradle-Plugin-User-Guide-Chinese-Verision
git地址：https://github.com/AvatarQing/Gradle-Plugin-User-Guide-Chinese-Verision
解释：
Gradle Android插件用户指南翻译
项目名：Algorithms
git地址：https://github.com/pedrovgs/Algorithms
解释：
Solutions for some common algorithm problems written in Java.
项目名：EasyAndroidResources
git地址：https://github.com/CaMnter/EasyAndroidResources
解释：
源码解释，算法，小知识
项目名：RxDocs
git地址：https://github.com/mcxiaoke/RxDocs
解释：
Rx和RxJava文档中文翻译项目
项目名：gold-miner
git地址：https://github.com/xitu/gold-miner
解释:
掘金翻译计划，翻译掘金上优质的英文文章 http://gold.xitu.io
项目名：awesome-resources
git地址：https://github.com/lyfeyaj/awesome-resources
解释：
开发资源总结
项目名：skill-map
git地址：https://github.com/TeamStuQ/skill-map
解释：
StuQ 程序员技能图谱
项目名：AndroidStudyCode
git地址：https://github.com/D-clock/AndroidStudyCode
解释：
关于Android的一些原理学习和代码实现
项目名：Gitbook
git地址：https://github.com/dodola/Gitbook
解释：
收录找到的不错的文档
项目名：android-tech-frontier
git地址：https://github.com/hehonghui/android-tech-frontier
解释：
一个定期翻译国外Android优质的技术、开源库、软件架构设计、测试等文章的开源项目
项目名：AndroidSystemUiTraining
git地址：https://github.com/D-clock/AndroidSystemUiTraining
解释：
本代码库整理总结 Android 系统自身UI特性，主要包含代码实践和特性总结两方面的内容。
标题：Android 开发绕不过的坑
文章地址：http://bugly.qq.com/bbs/forum.php?mod=viewthread&tid=498
解释：
Android 开发绕不过的坑：你的 Bitmap 究竟占多大内存？
标题：useful-java-links
文章地址：https://github.com/Vedenin/useful-java-links
解释：
A list of useful Java frameworks, libraries, software and hello worlds examples
标题android-open-source-project-cracking
文章地址：https://github.com/wingjay/android-open-source-project-cracking
解释：
通过对流行的优质android开源项目分析、学习、仿写，最终理解，不仅帮你掌握最新的android技术，更能让你理解开源项目的精华之处，这些都是你成为一名高级android developer必不可少的
标题design_patterns
文章地址：https://github.com/me115/design_patterns
解释：
本书使用图形和代码结合的方式来解析设计模式
标题 awesome-react-native
文章地址：https://github.com/jondot/awesome-react-native
解释：
An "awesome" type curated list of React Native components, news, tools, and learning material
工具类:
项目名：XLog
git地址：https://github.com/promeG/XLog
预览:无
解释：Method call logging based on dexposed
项目名：AndroidCommon
git地址：https://github.com/h4de5ing/AndroidCommon
功能：基于Android系统Api封装常用工具类 http://19code.com