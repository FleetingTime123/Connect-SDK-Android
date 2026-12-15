# Connect SDK Android

[![Maven Central](http://img.shields.io/maven-central/v/com.connectsdk/connect-sdk-android.svg)](http://search.maven.org/#artifactdetails|com.connectsdk|connect-sdk-android|1.6.0|aar)
[![Apache License, 2.0](https://img.shields.io/github/license/ConnectSDK/Connect-SDK-Android.svg)](https://github.com/ConnectSDK/Connect-SDK-Android/blob/master/LICENSE)
[![Twitter](https://img.shields.io/badge/twitter-@ConnectSDK-blue.svg)](https://twitter.com/connectsdk)

Connect SDK is an open source framework that connects your mobile apps with multiple TV platforms. Because most TV platforms support a variety of protocols, Connect SDK integrates and abstracts the discovery and connectivity between all supported protocols.
This project can be built in Android Studio or directly with Gradle. Eclipse IDE is not supported since 1.5.0 version.

For more information, visit our [website](http://www.connectsdk.com/).

* [General information about Connect SDK](http://www.connectsdk.com/discover/)
* [Platform documentation & FAQs](http://www.connectsdk.com/docs/android/)
* [API documentation](http://www.connectsdk.com/apis/android/)

## 模块结构与构建

三个目录都是独立的 Android Library 模块，使用 `src/main/` 的标准布局，各自产出一个 AAR。代码和本地 JAR 都在同一个 Git 仓库里，克隆、拉取和推送都只需在根目录操作一次。

| 模块 | 职责 | 依赖与本地 JAR |
| --- | --- | --- |
| `:core` | 设备发现、通用控制接口、DLNA、AirPlay、LG webOS 等 | `core/libs/lgcast-android-lib.jar`；不依赖另外两个模块 |
| `:google_cast` | Chromecast / Google Cast 发现与控制 | 依赖 `:core`；Google Cast SDK 由 Gradle 解析 |
| `:firetv` | Amazon Fire TV 发现与控制 | 依赖 `:core`；`firetv/libs/` 内的两个 Amazon JAR 随 AAR 打包 |

```bash
git clone https://github.com/FleetingTime123/Connect-SDK-Android.git
cd Connect-SDK-Android
```

用 JDK 17 和 Android SDK 34 在 Android Studio 中打开仓库根目录。运行 `./gradlew assembleRelease`（Windows：`.\gradlew.bat assembleRelease`）可构建全部三个模块；只构建某个模块时，使用对应的任务，例如 `:firetv:assembleRelease`。AAR 位于各模块的 `build/outputs/aar/`。

## 从源码接入 Android App

若本仓库位于宿主工程的 `Connect-SDK-Android/` 目录，在宿主的 `settings.gradle` 中加入要使用的模块：

```groovy
// core 是基础库，可按需省略 Google Cast 或 Fire TV。
include ':core', ':google_cast', ':firetv'
project(':core').projectDir = file('Connect-SDK-Android/core')
project(':google_cast').projectDir = file('Connect-SDK-Android/google_cast')
project(':firetv').projectDir = file('Connect-SDK-Android/firetv')
```

宿主工程需提供兼容的 Android Library Gradle 插件，并配置 `google()` 和 `mavenCentral()`。在 App 模块的 `build.gradle` 中按需加入：

```groovy
dependencies {
    implementation project(':core')
    implementation project(':google_cast')
    implementation project(':firetv')
}
```

两个扩展都会传递依赖 `:core`。如果 App 已经依赖旧版的完整 Connect SDK AAR，切换到这些模块时应移除旧依赖，避免类重复。同步 Gradle 后，按下文配置 App 的权限和元数据，并在开始发现前注册所需的扩展：

```java
import com.connectsdk.discovery.DiscoveryManager;
import com.connectsdk.discovery.provider.CastDiscoveryProvider;
import com.connectsdk.discovery.provider.FireTVDiscoveryProvider;
import com.connectsdk.service.CastService;
import com.connectsdk.service.FireTVService;

// 在 App 初始化发现时，只注册已接入的扩展。
DiscoveryManager.init(context);
DiscoveryManager manager = DiscoveryManager.getInstance();
manager.registerDeviceService(CastService.class, CastDiscoveryProvider.class);
manager.registerDeviceService(FireTVService.class, FireTVDiscoveryProvider.class);
```

## 从 JitPack 接入

拆分后的版本打 Tag 并推送后，在宿主工程的依赖仓库中加入 JitPack。想一次引入全部模块，使用 `com.github.FleetingTime123:Connect-SDK-Android:TAG`；想按需引入，使用 `com.github.FleetingTime123.Connect-SDK-Android:core:TAG`、`:google_cast:TAG` 或 `:firetv:TAG`。将 `TAG` 替换为实际发布的版本标签。

### Permissions to include in manifest
* Required for SSDP & Chromecast/Zeroconf discovery
 - `android.permission.INTERNET`
 - `android.permission.CHANGE_WIFI_MULTICAST_STATE`
* Required for interacting with devices
 - `android.permission.ACCESS_NETWORK_STATE`
 - `android.permission.ACCESS_WIFI_STATE`
* Required for storing device pairing information
 - `android.permission.WRITE_EXTERNAL_STORAGE`

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>
<uses-permission android:name="android.permission.CHANGE_WIFI_MULTICAST_STATE"/>
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

### Metadata for application tag
This metadata tag is necessary to enable Chromecast support.

```xml
<application ... >
    ...

    <meta-data
        android:name="com.google.android.gms.version"
        android:value="@integer/google_play_services_version" />

</application>
```

### Proguard configuration
Add the following line to your proguard configuration file (otherwise `DiscoveryManager` won't be able to set any `DiscoveryProvider`).

```
-keep class com.connectsdk.**       { * ; }
```

### Tests
旧版测试仍保留在各模块的 `test/src/`，尚未接入当前 Gradle 测试任务。

## Limitations/Caveats

### Subtitles

- DLNA service support `SRT` format only. Since there is no official specification for them, subtitles may not work on all DLNA-compatible devices. This feature has been tested and works on LG WebOS and Netcast TVs.
- FireTV service supports `WebVTT` format only. Subtitles on Fire TV are hidden by default. To display them, the user should manually pick one in the media player (click the "Options" button on the remote). The Fling SDK doesn't provide any way to make them appear remotely.
- Google Cast service supports `WebVTT` format only. Servers providing subtitles and media files should support CORS headers, otherwise they are not displayed. The simplest change is to send this HTTP response header for your subtitles: `Access-Control-Allow-Origin: *`. More information is here: [https://developers.google.com/cast/docs/android_sender#cors-requirements](https://developers.google.com/cast/docs/android_sender#cors-requirements).
- Netcast service support `SRT` format only. It uses DLNA and has the same restrictions as DLNA service.
- WebOS service supports `WebVTT` format only. The server providing subtitles should support CORS headers, similarly to Cast service's requirements.



## Contact
* Twitter [@ConnectSDK](https://www.twitter.com/ConnectSDK)
* Ask a question on Stack Overflow with the [Connect-SDK tag](https://stackoverflow.com/tags/connect-sdk) (or [TV tag](https://stackoverflow.com/tags/tv))
* General Inquiries info@connectsdk.com
* Developer Support support@connectsdk.com
* Partnerships partners@connectsdk.com

## Credits
Connect SDK for Android makes use of the following projects, some of which are open-source.

* [Amazon Fling SDK](https://developer.amazon.com/fling)
  - [Amazon Fling SDK Terms of Service](https://developer.amazon.com/public/support/pml.html)
* [Android-DLNA](https://code.google.com/p/android-dlna/) (Apache License, Version 2.0)
* [Google Cast SDK](https://developers.google.com/cast/)
  - [Google Cast SDK Additional Developer Terms of Service](https://developers.google.com/cast/docs/terms)
  - [Google APIs Terms of Service](https://developers.google.com/terms/)
* [Java-WebSocket](https://github.com/TooTallNate/Java-WebSocket) (MIT)
* [JmDNS](http://jmdns.sourceforge.net) (Apache License, Version 2.0)

These projects are used in tests:
* [Mockito](http://mockito.org/) (MIT)
* [Robolectric](http://robolectric.org) (MIT)
* [PowerMock](https://github.com/jayway/powermock) (Apache License, Version 2.0)
* [XMLUnit](http://www.xmlunit.org/) (Apache License, Version 2.0)

## License
Copyright (c) 2013-2015 LG Electronics.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

> http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
