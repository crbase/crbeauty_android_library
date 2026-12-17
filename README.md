# CRBeauty Android AAR

用于通过 JitPack 分发 `CRBeauty-4.0.0.aar`。

## Gradle 接入

在 `settings.gradle` 中加入 JitPack：

```gradle
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://jitpack.io' }
    }
}
```

在模块 `build.gradle` 中加入依赖：

```gradle
dependencies {
    implementation 'com.github.crbase:crbeauty_android_library:4.0.0'
}
```

## 发布到 JitPack

1. 将本目录推送到 GitHub 仓库 `https://github.com/crbase/crbeauty_android_library.git`
2. 推送本地标签 `4.0.0`
3. 在 JitPack 打开：`https://jitpack.io/#crbase/crbeauty_android_library/4.0.0`

对应的 JitPack 安装命令见 `jitpack.yml`。
