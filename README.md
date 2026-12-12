# 多开管理器 · 安卓微信系统双开

Windows「多开管理器」的安卓伴侣：**用系统工作资料 / 厂商双开跑官方微信**，降低封号风险，支持官方更新。

## 为什么不用虚拟分身引擎

| 路线 | 封号风险 | 稳定性 / 更新 |
| --- | --- | --- |
| 虚拟引擎（VA / BlackBox 类） | 高 | 差，微信一更常挂 |
| **系统双开 / 工作资料（本应用）** | **相对低** | **好，可商店更新** |

## 能力

1. 一键创建 **工作资料** 分身空间  
2. 将本机已装官方微信装入分身（`installExistingPackage`）或引导商店安装  
3. 主微信 / 分身微信一键打开  
4. 按厂商引导系统双开（小米 / 华为 / OPPO / vivo / 三星等）

## 限制

- 多数机型稳定方案是 **主微信 + 1 个分身（共 2 个）**  
- 无法承诺永不封号；请使用官方微信，勿改包 / Root 插件  
- 部分系统可能限制工作资料创建，请改用厂商双开

## 构建

需要 JDK 17 与 Android SDK：

```powershell
$env:JAVA_HOME = "C:\Program Files\Microsoft\jdk-17.0.21.103-hotspot"
$env:ANDROID_HOME = "C:\Users\meand\Android\Sdk"
.\gradlew.bat assembleDebug assembleRelease
```

产物：

- 调试安装包：`dist/多开管理器-1.0.0-debug.apk`（可直接安装）
- 发布包：`app/build/outputs/apk/release/app-release-unsigned.apk`（需自行签名）

## 包名

`com.duokai.manager`
