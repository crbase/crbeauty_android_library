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