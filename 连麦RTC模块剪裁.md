<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [1 什么是连麦RTC依赖剪裁](#1-%E4%BB%80%E4%B9%88%E6%98%AF%E8%BF%9E%E9%BA%A6rtc%E4%BE%9D%E8%B5%96%E5%89%AA%E8%A3%81)
- [2 为什么需要做连麦RTC依赖剪裁](#2-%E4%B8%BA%E4%BB%80%E4%B9%88%E9%9C%80%E8%A6%81%E5%81%9A%E8%BF%9E%E9%BA%A6rtc%E4%BE%9D%E8%B5%96%E5%89%AA%E8%A3%81)
- [3 使用方式](#3-%E4%BD%BF%E7%94%A8%E6%96%B9%E5%BC%8F)
  - [3.1 版本要求](#31-%E7%89%88%E6%9C%AC%E8%A6%81%E6%B1%82)
  - [3.2 依赖配置](#32-%E4%BE%9D%E8%B5%96%E9%85%8D%E7%BD%AE)
- [4 FAQ](#4-faq)
  - [4.1 是否需要对 Demo层代码（开源代码部分）作改动？](#41-%E6%98%AF%E5%90%A6%E9%9C%80%E8%A6%81%E5%AF%B9-demo%E5%B1%82%E4%BB%A3%E7%A0%81%E5%BC%80%E6%BA%90%E4%BB%A3%E7%A0%81%E9%83%A8%E5%88%86%E4%BD%9C%E6%94%B9%E5%8A%A8)
  - [4.2 Demo层代码的连麦相关代码文件，是否可以删除？](#42-demo%E5%B1%82%E4%BB%A3%E7%A0%81%E7%9A%84%E8%BF%9E%E9%BA%A6%E7%9B%B8%E5%85%B3%E4%BB%A3%E7%A0%81%E6%96%87%E4%BB%B6%E6%98%AF%E5%90%A6%E5%8F%AF%E4%BB%A5%E5%88%A0%E9%99%A4)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### 1 什么是连麦RTC依赖剪裁

连麦RTC依赖剪裁是多场景SDK支持的一种空壳技术方案，可以在依赖配置中按需选择想要的RTC依赖，也可以全部移除。移除后对应的连麦和RTC功能无法使用，但是不影响代码编译和其他功能的运行。

为了进一步缩减APP包体积，多场景SDK支持对连麦RTC模块的依赖进行按需裁剪甚至完全移除。

一般要进行连麦的话，仅保留一个RTC的引用依赖即可。排除另外两个RTC引用依赖后，可以大大缩减包体积。

### 2 为什么需要做连麦RTC依赖剪裁

1. 进一步缩减包体积；
2. 加快编译速度；

### 3 使用方式

#### 3.1 版本要求

多场景全版本支持

#### 3.2 依赖配置

```groovy
api ('net.polyv.android:polyvSDKLiveScenes:x.y.z'){
    exclude group: 'com.plv.rtc',module:'plvARTC'
    exclude group: 'com.plv.rtc',module:'plvURTC'
    exclude group: 'com.plv.rtc',module:'plvTRTC'
}
implementation 'com.plv.rtc:plvARTCEmpty:x.y.z'
implementation 'com.plv.rtc:plvURTCEmpty:x.y.z'
implementation 'com.plv.rtc:plvTRTCEmpty:x.y.z'
```

empty后缀的包就是空壳包，排除原先的rtc包并依赖空壳包就完成了剪裁。

注意，请选择当前项目所用到的rtc的版本。（可以通过AndroidStudio左下角的External Libraries查看）

### 4 FAQ

#### 4.1 是否需要对 Demo层代码（开源代码部分）作改动？
不需要

#### 4.2 Demo层代码的连麦相关代码文件，是否可以删除？
可以，但是不建议。

如果不想使用连麦功能，只要开播端不发起连麦即可，观看端自然不做任何响应。