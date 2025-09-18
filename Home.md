

# 1) `Home`（首页 / Home）

```markdown
# FHook 文档 / FHook Docs

> **FHook**：免 Root 的 Android Java 层 HOOK 框架（Android 9+）。  
> 支持拦截/查看/修改任意 Java 方法的**入参与返回值**，支持**按类/按实例批量 Hook**，覆盖常见系统关键点（类加载、设备指纹、SP 写入、签名读取等）。

> **FHook**: A root-free Android Java-layer HOOK framework (Android 9+).  
> Intercept/view/modify **arguments & return values** of any Java method, support **class/instance-wide hooks**, and cover common system touchpoints (class loading, device fingerprinting, SharedPreferences writes, signature queries, etc.).

## 快速入口 / Quick Links
- [[Quick Start]]
- [[Installation & Versioning]]
- [[API Reference]]
- [[Hook Recipes]]
- [[Advanced Tips]]
- [[Troubleshooting]]
- [[Build from Source]]
- [[Changelog]]
- [[Security & Ethics]]
- [[Sponsorship & License]]

> 使用前请阅读 [[Security & Ethics]]。如需商业授权与合作，见 [[Sponsorship & License]]。  
> Please read [[Security & Ethics]] before use. For commercial licensing & cooperation, see [[Sponsorship & License]].
```

---

# 2) `_Sidebar`（侧边栏 / Sidebar）

```markdown
### 目录 / Contents
- [[Home]]
- [[Quick Start]]
- [[Installation & Versioning]]
- [[API Reference]]
- [[Hook Recipes]]
- [[Advanced Tips]]
- [[Troubleshooting]]
- [[Build from Source]]
- [[Changelog]]
- [[Security & Ethics]]
- [[Sponsorship & License]]
```

---

# 3) `Quick Start`

````markdown
# Quick Start

> 本页带你 10 分钟完成集成并写出第一个 Hook。/ Get FHook running in 10 minutes.

## 1) 添加仓库 / Add repository (JitPack)

**Groovy – `settings.gradle`**
```groovy
dependencyResolutionManagement {
  repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
  repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
  }
}
````

**Kotlin DSL – `settings.gradle.kts`**

```kotlin
dependencyResolutionManagement {
  repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
  repositories {
    mavenCentral()
    maven(url = "https://jitpack.io")
  }
}
```

## 2) 添加依赖 / Add dependency

> 版本跟随你的最新 tag / release，例如 `2.2`（或与 tag 命名一致的 `v2.2`）([[GitHub](https://github.com/Rift0911/FHook)][1])

```groovy
dependencies {
  implementation "com.github.Rift0911:fhook:2.2"
}
```

## 3) 初始化 / Initialization

在 `Application#onCreate()` 早期调用；或按自动初始化策略：

```java
// Manual
FHook.init(this);              // Application.onCreate()

// Auto via attachBaseContext (见 README 示例)
@Override protected void attachBaseContext(Context base) {
  if (FCFG.IS_APP_INIT_AUTO) {
    FHook.init(base);
  }
  super.attachBaseContext(base);
}
```

> `FCFG.IS_APP_INIT_AUTO` 来自配置类（示例代码中展示）。/ `FCFG.IS_APP_INIT_AUTO` appears in your sample config. ([[GitHub](https://github.com/Rift0911/FHook)][1])

## 4) 第一个 Hook / First Hook

```java
// 以普通方法为例：修改入参与返回值（链式 DSL 来自 FHook.hook(Method)）
Method m = THook.class.getMethod("fun_I_III", int.class, int.class, int.class);
FHook.hook(m)
  .setOrigFunRun(true)                 // 先执行原方法
  .setHookEnter((thiz, args, types, hh) -> {
      args.set(0, 6666);               // 改第一个参数
      android.util.Log.d("FHook","enter args=" + args);
  })
  .setHookExit((ret, type, hh) -> {
      android.util.Log.d("FHook","exit ret=" + ret);
      return 8888;                     // 强制修改返回值
  })
  .commit();
```

## 5) 系统方法示例 / System method example

```java
// 伪造 ANDROID_ID: Settings.Secure.getString(ContentResolver, String)
Method sysGet = Settings.Secure.class.getMethod("getString",
                   ContentResolver.class, String.class);
FHook.hook(sysGet)
  .setOrigFunRun(true)
  .setHookEnter((thiz, args, types, hh) -> {
      String key = (String) args.get(1);
      hh.extras.put("key", key);       // 在 HookHandle.extras 暂存
  })
  .setHookExit((ret, type, hh) -> {
      String key = (String) hh.extras.get("key");
      if ("android_id".equalsIgnoreCase(key)) return "a1b2c3d4e5f6a7b8";
      return ret;
  })
  .commit();
```

> README 建议遇到接口/桥接方法，优先用 `FHookTool.findMethod4Impl` 找实现再 Hook，以提升成功率。/ For bridge/interface methods, use `FHookTool.findMethod4Impl(...)` first. ([[GitHub](https://github.com/Rift0911/FHook)][1])

## 6) 运行环境 / Runtime

* Android 9+（API 28+）、免 Root；真机/模拟器均可
* 目标类若受混淆，调试期建议 keep（见 README 附注）([[GitHub](https://github.com/Rift0911/FHook)][1])

````

---

# 4) `Installation & Versioning`

```markdown
# Installation & Versioning

## 获取方式 / How to get
- JitPack: `com.github.Rift0911:fhook:<version>`
- 建议固定具体版本（如 `2.2`）而非 `+`，确保可复现构建。

## 版本号规范 / Versioning
- Tag 是否携带 `v` 请与 Releases 保持一致（如 `2.2` 或 `v2.2`）。
- 发布流程建议：先更新 [[Changelog]] 与 Wiki，再打 Tag/Release。

## 兼容性矩阵 / Compatibility Matrix (示例)
| FHook | Android | AGP     | JDK | Notes        |
|------:|:-------:|:-------:|:---:|--------------|
| 2.2   | 28+     | 8.1–8.6 | 17  | Stable       |
| 2.1   | 28+     | 8.0–8.5 | 17  |              |

> NDK/CMake 仅当你本地二开需要，见 [[Build from Source]]。
````

---

# 5) `API Reference`

````markdown
# API Reference

> 本页对核心类与常用方法进行说明（依据仓库 README 中展示的 API 形态与调用范式）:contentReference[oaicite:5]{index=5}  
> This page documents the core classes & methods as reflected by public samples in README.

---

## 1. 类概览 / Class Overview
- **`top.feadre.fhook.FHook`**：框架主入口（初始化、全局查询、创建 Hook）。  
- **`top.feadre.fhook.FHookTool`**：工具方法（如定位接口方法的真实实现 `findMethod4Impl`）。  
- **`top.feadre.fhook.HookHandle`**：一次 Hook 回调的上下文句柄（含 `extras` 临时存储区等）。  
- **`top.feadre.fhook.FCFG_fhook` or `FCFG`**：配置项（如 `IS_APP_INIT_AUTO`）。

> 以上命名与职责来自 README 示例与命名约定；若源码中有差异，请以源码注释为准并在本页补充。

---

## 2. 初始化 / Initialization
```java
boolean FHook.init(Context appContext); // 成功返回 true
boolean FHook.isInited();               // 是否已初始化
void    FHook.unInit();                 // 反初始化
````

* 建议在 `Application#onCreate()` 尽早调用，以覆盖更多早期调用点。

---

## 3. 全局操作 / Global Ops

```java
void FHook.unHookAll();   // 移除所有已安装的 Hook
void FHook.showHookInfo(); // 打印当前 Hook 状态（用于排查）
```

---

## 4. 创建 Hook / Create a Hook

### 4.1 通过反射方法句柄 / By java.lang.reflect.Method

```java
FHook.hook(Method target)
  .setOrigFunRun(boolean runOrig)                 // 是否先执行原方法
  .setHookEnter((thisObj, args, types, hh) -> {}) // 入口回调
  .setHookExit((ret, retType, hh) -> ret)         // 出口回调（返回最终结果）
  .commit();                                      // 安装 Hook
```

* `args`：可修改的实参数组视图；修改将作用到后续调用。
* `hh`：`HookHandle`，提供 `extras`（`Map<String,Object>`）用于在 enter/exit 间传递数据。
* 当 `setOrigFunRun(true)`：先执行原方法，再进入 `setHookExit`；否则直接走 `setHookExit`（可完全短路）。

### 4.2 指定重载（示意） / Specify overload (example)

```java
Method m = Some.class.getMethod("foo", String.class, int.class);
FHook.hook(m).setHookEnter(...).setHookExit(...).commit();
```

---

## 5. 工具方法 / FHookTool

```java
// 定位接口/桥接方法的真实实现，返回可 Hook 的实现 Method
Method FHookTool.findMethod4Impl(Object instanceOrClass, Method ifaceMethod);
```

* 用于 `SharedPreferences.Editor`、`PackageManager` 等存在接口代理或桥接场景，能提升 Hook 成功率与稳定性。
* README 专门提醒“不要直接 Hook 某些桥接/反射入口（如 `Class.forName` / `ClassLoader.loadClass` 同时 Hook 容易递归/死锁；对 `Method.invoke` 等不建议直接 Hook）”([[GitHub](https://github.com/Rift0911/FHook)][1])。

---

## 6. 回调上下文 / HookHandle

* `hh.extras`：在 `enter` 与 `exit` 之间传递上下文（如存入 key 再在出口读取）([[GitHub](https://github.com/Rift0911/FHook)][1])。
* 线程模型：回调运行在**调用线程**；避免在 UI 线程做重操作。([[GitHub](https://github.com/Rift0911/FHook)][1])

---

## 7. 限制与建议 / Constraints & Advice

* **互斥建议**：不要同时 Hook `Class.forName(...)` 与 `ClassLoader.loadClass(...)`（存在递归路径风险）。
* **桥接/反射方法**：优先定位真实实现方法再 Hook（`FHookTool.findMethod4Impl`）。
* **混淆**：调试期给框架类与必要目标类添加 keep 规则（README 附注中已给出示例）([[GitHub](https://github.com/Rift0911/FHook)][1])。

````

---

# 6) `Hook Recipes`

```markdown
# Hook Recipes / 实战菜谱

> 贴近真实开发与灰盒验证场景，示例默认“先观测后介入”。

## A. 谁在查签名（只打印） / Who queries signatures (log-only)
```java
// PackageManager#getPackageInfo(String, int)
// 打印调用栈片段与目标包名；默认不篡改返回值
FHook.hook(
  android.app.ApplicationPackageManager.class.getMethod(
      "getPackageInfo", String.class, int.class)
)
.setOrigFunRun(true)
.setHookEnter((thiz, args, types, hh) -> {
    String pkg = (String) args.get(0);
    int flags  = (int) args.get(1);
    boolean askSign = ((flags & 0x40) != 0) || ((flags & 0x08000000) != 0); // GET_SIGNATURES/GET_SIGNING_CERTIFICATES
    if (askSign) {
      String caller = new Throwable().getStackTrace()[2].toString();
      android.util.Log.d("FHook.PMS", "caller=" + caller + " getPackageInfo(" + pkg + "," + flags + ")");
    }
})
.commit();
````

> 若需“可选替换”签名，可在 `setHookExit` 中读取原返回 `PackageInfo` 并按需构造字段（示意），但请确保合法授权。

---

## B. SharedPreferences 写入监控 / Monitor SharedPreferences writes

```java
// EditorImpl.putString / apply / commit
Class<?> EDIT = Class.forName("android.app.SharedPreferencesImpl$EditorImpl");

// 真实实现方法：可用 FHookTool.findMethod4Impl 对接口方法定位
Method putString = EDIT.getDeclaredMethod("putString", String.class, String.class);
FHook.hook(putString).setOrigFunRun(true).setHookEnter((t, a, ty, hh)->{
  android.util.Log.d("FHook.SP","putString key="+a.get(0)+" val="+a.get(1));
}).commit();

FHook.hook(EDIT.getDeclaredMethod("apply")).setOrigFunRun(true)
  .setHookEnter((t,a,ty,hh)->android.util.Log.d("FHook.SP","apply()")).commit();

FHook.hook(EDIT.getDeclaredMethod("commit")).setOrigFunRun(true)
  .setHookEnter((t,a,ty,hh)->android.util.Log.d("FHook.SP","commit()")).commit();
```

---

## C. ClassLoader 延迟 Hook / Lazy-hook via ClassLoader

```java
// 在目标类加载时机附近再挂具体方法，避免“类尚未加载”失败
Method loadClass = ClassLoader.class.getDeclaredMethod("loadClass", String.class, boolean.class);
FHook.hook(loadClass)
  .setOrigFunRun(true)
  .setHookExit((ret, ty, hh) -> {
     if (ret instanceof Class && ((Class<?>)ret).getName().equals("com.target.SomeClass")) {
        Method m = ((Class<?>)ret).getDeclaredMethod("target");
        FHook.hook(m).setHookEnter((t,a,ts,h)->{/*...*/}).commit();
     }
     return ret;
  })
  .commit();
```

---

## D. Activity 页面追踪 / Page tracing

```java
Method onResume = android.app.Activity.class.getDeclaredMethod("onResume");
FHook.hook(onResume).setOrigFunRun(true).setHookEnter((t,a,ts,hh)->{
  android.util.Log.d("FHook.Page", t.getClass().getName()+"#onResume");
}).commit();
```

---

## E. 设备指纹关键点 / Device fingerprint touchpoints

* `Settings.Secure.getString(resolver, "android_id")`（见 Quick Start 示例）
* `Build.getSerial()`、`Settings.Secure.ANDROID_ID`、`TelephonyManager.getDeviceId/SubscriberId`（按需扩展）

````

---

# 7) `Advanced Tips`

```markdown
# Advanced Tips / 进阶技巧

## 1) 桥接/接口方法优先定位实现
- 使用 `FHookTool.findMethod4Impl(instanceOrClass, ifaceMethod)` 找真实实现再 Hook，显著降低失败率。

## 2) 互斥点避免递归
- 不建议同时 Hook `Class.forName` 与 `ClassLoader.loadClass`（存在递归路径与死锁风险）。:contentReference[oaicite:10]{index=10}

## 3) `HookHandle.extras` 作为“临时寄存器”
- 在 enter 保存上下文（如 key、时间戳），在 exit 读取，实现无锁传递。

## 4) 性能与稳定性
- 只 Hook 必要的方法；批量 Hook 时评估启动时延。
- 回调运行在**调用线程**：UI 线程慎做重操作（I/O、网络）。:contentReference[oaicite:11]{index=11}

## 5) 混淆与 Keep
- 调试期可临时 keep 框架类与必要目标类（README 已给出示例）:contentReference[oaicite:12]{index=12}
````

---

# 8) `Troubleshooting`

```markdown
# Troubleshooting / 故障排查

## A. 找不到类/方法 / Class or method not found
- 目标类尚未加载：改用[[ClassLoader 延迟 Hook|Hook Recipes#c-classloader-延迟-hook]]。
- 混淆导致签名不匹配：为目标类/方法增加 keep 或查明真实签名。
- 重载未精确：用 `getMethod("name", ParamTypes...)` 指定参数类型顺序。

## B. 回调触发但崩溃 / Crashes after callback
- 返回值类型不兼容：`setHookExit` 返回值需与原方法一致。
- 修改 `args` 越界或写入不可变对象：先打印验证再修改。

## C. 大量 Hook 导致卡顿 / Many hooks cause jank
- 缩小覆盖面；对“高频短栈”函数慎重（如日志/反射/类加载桥接）。
- 必要时在回调内加采样或速率限制。

## D. JitPack 构建问题 / JitPack build issues
- 栈版本（JDK/AGP）不匹配；参考 [[Installation & Versioning]] 与 [[Build from Source]]。
```

---

# 9) `Build from Source`

````markdown
# Build from Source

> 若仅作为依赖方通常无需本页；仅当你二开框架或参与贡献时需要。

## 环境（示例）
- JDK 17
- Android Gradle Plugin 8.1–8.6
- （如涉及 native）NDK r27、CMake 3.22+

## 步骤
```bash
git clone https://github.com/Rift0911/FHook.git
cd FHook
./gradlew clean assembleRelease
````

## 备注

* 如需固定 CI 环境，建议维护 `jitpack.yml`（参见仓库根目录）。([[GitHub](https://github.com/Rift0911/FHook)][1])

````

---

# 10) `Changelog`

```markdown
# Changelog

> 与 Tag / Releases 同步；每个版本标题简洁、条目明确。

## 2.2
- Optimize register allocation logic
- Enhance stability for complex/large method hooking
(参考 README 展示的更新点) :contentReference[oaicite:14]{index=14}

## 2.1
- Improve wide-register pairing
- Fix crash in tail-only mode

## 2.0
- Initial public release (core Java-layer hook)
````

---

# 11) `Security & Ethics`

```markdown
# Security & Ethics

FHook 仅用于**学习、调试、教学与研究**：
- 不得用于违反法律法规、平台政策或侵犯他人权益的场景；
- 使用风险与后果由使用者自行承担；
- 测试第三方 App 前请取得合法授权，并在可控环境中进行；
- 避免干扰生产系统与用户数据。

FHook is intended for **educational and research** purposes only.  
Do not use it in any illegal or non-compliant scenario. You are solely responsible for the risks and consequences.
```

---

# 12) `Sponsorship & License`

```markdown
# Sponsorship & License

## Sponsorship / 赞助
- 欢迎 Star ⭐、提交 PR、分享使用经验；
- 商业合作、定制功能、技术支持：请通过仓库主页的联系方式或 Issues 与我们沟通。
- 赞助通道见仓库 README（微信/支付宝）:contentReference[oaicite:15]{index=15}

## License / 许可
- 个人学习研究免费；商业/企业使用需遵守仓库中的 `LICENSE.agent-binary` 与 Apache-2.0。
- 具体条款以仓库根目录中的许可证文件为准。:contentReference[oaicite:16]{index=16}
```

---

## 放到 Wiki 的最简步骤

1. 仓库顶部 **Wiki → Create the first page**，把 **Home** 内容粘贴保存；
2. 点 **Add a custom sidebar** 或新建 `_Sidebar`，粘贴侧边栏内容保存；
3. 依次 **New page** 创建：
   `Quick Start`、`Installation & Versioning`、`API Reference`、`Hook Recipes`、`Advanced Tips`、`Troubleshooting`、`Build from Source`、`Changelog`、`Security & Ethics`、`Sponsorship & License`，把上面的内容粘进去即可。

---

### 说明与来源

* API 形态、配置名与使用范式来自你仓库 README 中的公开片段与示例（如 `FHook.hook(Method).setOrigFunRun().setHookEnter().setHookExit().commit()`、`FHook.unHookAll/showHookInfo`、`FHookTool.findMethod4Impl`、`HookHandle.extras`、`FCFG.IS_APP_INIT_AUTO`、以及“避免同时 Hook `Class.forName` 与 `ClassLoader.loadClass`”等注意事项）。这些都可在你的仓库首页 README 中找到对应表述和代码示例。([[GitHub](https://github.com/Rift0911/FHook)][1])

