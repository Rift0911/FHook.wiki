<html><body>

<h1>FHook Docs / FHook 文档</h1>
<p><strong>FHook is a root-free Android Java-layer HOOK framework (Android 9+).</strong><br>
<strong>FHook：免 Root 的 Android Java 层 HOOK 框架（Android 9+）。</strong></p>
<p>Intercept / inspect / modify arguments and return values of Java methods; support class/instance-wide hooks; cover class loading, device fingerprinting, SharedPreferences writes, signature queries, etc.<br>
可拦截/查看/修改任意 Java 方法的入参与返回值；支持按类/按实例批量 Hook；覆盖类加载、设备指纹、SharedPreferences 写入、签名读取等关键点。</p>
<h2>Quick Links / 快速入口</h2>
<p>[[Quick Start]] · [[Installation &amp; Versioning]] · [[API Reference]] · [[Hook Recipes]] · [[Advanced Tips]] · [[Troubleshooting]] · [[Build from Source]] · [[Changelog]] · [[Security &amp; Ethics]] · [[Sponsorship &amp; License]]<br>
进入：[[Quick Start]] · [[Installation &amp; Versioning]] · [[API Reference]] · [[Hook Recipes]] · [[Advanced Tips]] · [[Troubleshooting]] · [[Build from Source]] · [[Changelog]] · [[Security &amp; Ethics]] · [[Sponsorship &amp; License]]</p>
<p>Please read [[Security &amp; Ethics]] before use; for business licensing see [[Sponsorship &amp; License]].<br>
使用前请阅读 [[Security &amp; Ethics]]；商业授权见 [[Sponsorship &amp; License]]。</p>
<hr>
<h2>Page: <strong>_Sidebar</strong></h2>
<h3>Contents / 目录</h3>
<ul>
<li>
<p>[[Home]]</p>
</li>
<li>
<p>[[Quick Start]]</p>
</li>
<li>
<p>[[Installation &amp; Versioning]]</p>
</li>
<li>
<p>[[API Reference]]</p>
</li>
<li>
<p>[[Hook Recipes]]</p>
</li>
<li>
<p>[[Advanced Tips]]</p>
</li>
<li>
<p>[[Troubleshooting]]</p>
</li>
<li>
<p>[[Build from Source]]</p>
</li>
<li>
<p>[[Changelog]]</p>
</li>
<li>
<p>[[Security &amp; Ethics]]</p>
</li>
<li>
<p>[[Sponsorship &amp; License]]</p>
</li>
</ul>
<hr>
<h2>Page: <strong>Quick Start</strong></h2>
<h1>Quick Start / 快速开始</h1>
<p>Get FHook running in 10 minutes.<br>
10 分钟跑通 FHook。</p>
<h3>1) Add repository (JitPack) / 添加仓库（JitPack）</h3>
<p><strong>Groovy — <code>settings.gradle</code></strong><br>
<strong>Groovy — <code>settings.gradle</code></strong></p>
<pre><code class="language-groovy">dependencyResolutionManagement {
  repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
  repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
  }
}
</code></pre>
<p><strong>Kotlin DSL — <code>settings.gradle.kts</code></strong><br>
<strong>Kotlin DSL — <code>settings.gradle.kts</code></strong></p>
<pre><code class="language-kotlin">dependencyResolutionManagement {
  repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
  repositories {
    mavenCentral()
    maven(url = "https://jitpack.io")
  }
}
</code></pre>
<h3>2) Add dependency / 添加依赖</h3>
<p>Use the latest Release/Tag (e.g., <code>2.2</code>; if your tag is <code>v2.2</code>, use <code>v2.2</code>).<br>
使用最新 Release/Tag（如 <code>2.2</code>；若 Tag 为 <code>v2.2</code>，此处也用 <code>v2.2</code>）。</p>
<pre><code class="language-groovy">dependencies {
  implementation "com.github.Rift0911:fhook:2.2"
}
</code></pre>
<h3>3) Initialization / 初始化</h3>
<p>Call early in <code>Application#onCreate()</code> or auto-init in <code>attachBaseContext</code>.<br>
在 <code>Application#onCreate()</code> 早期调用；或在 <code>attachBaseContext</code> 中自动初始化。</p>
<pre><code class="language-java">// Manual
FHook.init(this);

// Auto in attachBaseContext
@Override protected void attachBaseContext(Context base) {
  if (FCFG.IS_APP_INIT_AUTO) {
    FHook.init(base);
  }
  super.attachBaseContext(base);
}
</code></pre>
<h3>4) First Hook / 第一个 Hook</h3>
<p>Modify arguments and return value (replace with your own demo method).<br>
修改入参与返回值（将方法名/参数替换为你的 Demo）。</p>
<pre><code class="language-java">Method m = THook.class.getMethod("fun_I_III", int.class, int.class, int.class);
FHook.hook(m)
  .setOrigFunRun(true)
  .setHookEnter((thiz, args, types, hh) -&gt; { args.set(0, 6666); })
  .setHookExit((ret, type, hh) -&gt; 8888)
  .commit();
</code></pre>
<h3>5) System example: spoof ANDROID_ID / 系统示例：伪造 ANDROID_ID</h3>
<pre><code class="language-java">Method sysGet = Settings.Secure.class.getMethod(
    "getString", ContentResolver.class, String.class);

FHook.hook(sysGet)
  .setOrigFunRun(true)
  .setHookEnter((thiz, args, types, hh) -&gt; hh.extras.put("key", args.get(1)))
  .setHookExit((ret, type, hh) -&gt; {
      String key = (String) hh.extras.get("key");
      if ("android_id".equalsIgnoreCase(key)) return "a1b2c3d4e5f6a7b8";
      return ret;
  })
  .commit();
</code></pre>
<h3>6) Runtime / 运行环境</h3>
<p>Android 9+ (API 28+), no root; works on real devices &amp; emulators.<br>
Android 9+（API 28+），免 Root；支持真机与模拟器。<br>
If targets are obfuscated, add keep rules while debugging.<br>
目标类若被混淆，调试期建议添加 keep 规则。</p>
<hr>
<h2>Page: <strong>Installation &amp; Versioning</strong></h2>
<h1>Installation &amp; Versioning / 安装与版本</h1>
<p>Get via JitPack: <code>com.github.Rift0911:fhook:&lt;version&gt;</code>; pin exact versions (e.g., <code>2.2</code>).<br>
通过 JitPack 获取：<code>com.github.Rift0911:fhook:&lt;version&gt;</code>；建议固定具体版本（如 <code>2.2</code>）。</p>
<p>Keep “v” consistent with Releases (<code>2.2</code> vs <code>v2.2</code>); recommended flow: update [[Changelog]] → update Wiki → tag/release.<br>
是否带 <code>v</code> 与 Releases 保持一致；建议流程：更新 [[Changelog]] → 更新 Wiki → 打 Tag/Release。</p>
<h3>Compatibility (example) / 兼容性（示例）</h3>

FHook | Android | AGP | JDK
-- | -- | -- | --
2.2 | 28+ | 8.1–8.6 | 17
2.1 | 28+ | 8.0–8.5 | 17


<hr>
<h2>Page: <strong>API Reference</strong></h2>
<h1>API Reference / API 参考</h1>
<p>Namespaces: <code>top.feadre.fhook.*</code>. Actual behavior follows your source.<br>
命名空间：<code>top.feadre.fhook.*</code>。以实际源码为准。</p>
<h3>Core Classes / 核心类</h3>
<p><strong><code>FHook</code></strong> — init, global ops, create hooks.<br>
<strong><code>FHook</code></strong> —— 初始化、全局管理、创建 Hook。</p>
<p><strong><code>FHookTool</code></strong> — helpers for locating real implementations behind interface/bridge/proxy.<br>
<strong><code>FHookTool</code></strong> —— 为接口/桥接/代理定位真实实现的辅助工具。</p>
<p><strong><code>HookHandle</code></strong> — per-call context; <code>extras</code> (Map&lt;String,Object&gt;) for enter→exit data passing.<br>
<strong><code>HookHandle</code></strong> —— 调用上下文；<code>extras</code>（Map&lt;String,Object&gt;）用于 enter→exit 传值。</p>
<p><strong><code>FCFG_fhook</code> / <code>FCFG</code></strong> — config (e.g., <code>IS_APP_INIT_AUTO</code>).<br>
<strong><code>FCFG_fhook</code> / <code>FCFG</code></strong> —— 配置项（如 <code>IS_APP_INIT_AUTO</code>）。</p>
<h3>Initialization / 初始化</h3>
<pre><code class="language-java">boolean FHook.init(Context appContext);
boolean FHook.isInited();
void    FHook.unInit();
</code></pre>
<h3>Global Ops / 全局操作</h3>
<pre><code class="language-java">void FHook.unHookAll();
void FHook.showHookInfo();
</code></pre>
<h3>Create a Hook (Method-based DSL) / 创建 Hook（基于 Method 的 DSL）</h3>
<pre><code class="language-java">FHook.hook(Method target)
  .setOrigFunRun(boolean runOrig)
  .setHookEnter((thisObj, args, types, hh) -&gt; {})
  .setHookExit((ret, retType, hh) -&gt; ret)
  .commit();
</code></pre>
<p><code>args</code> is mutable and affects the call; use <code>hh.extras</code> as a temporary register; with <code>setOrigFunRun(false)</code> you can short-circuit the original.<br>
<code>args</code> 可变且会影响调用；使用 <code>hh.extras</code> 作为临时寄存器；<code>setOrigFunRun(false)</code> 可短路原方法。</p>
<h3>Overload Selection (example) / 指定重载（示例）</h3>
<pre><code class="language-java">Method m = Some.class.getMethod("foo", String.class, int.class);
FHook.hook(m).setHookEnter(...).setHookExit(...).commit();
</code></pre>
<h3>FHookTool Helpers (top.feadre.fhook.FHookTool) / FHookTool 辅助功能</h3>
<p><strong><code>findMethod4Impl(Object instanceOrClass, Method ifaceMethod)</code></strong> — return the actual implementation Method behind interface/bridge/proxy; hook this <code>Method</code> for reliability.<br>
<strong><code>findMethod4Impl(Object instanceOrClass, Method ifaceMethod)</code></strong> —— 返回接口/桥接/代理背后的真实实现 <code>Method</code>；请 Hook 该实现方法以提升稳定性。<br>
Use cases: <code>SharedPreferences.Editor</code>, <code>PackageManager</code>, SDK proxies.<br>
适用：<code>SharedPreferences.Editor</code>、<code>PackageManager</code>、各类 SDK 代理。<br>
Why: avoids missed hooks, swallowed calls, or recursion.<br>
原因：避免未命中、被上层吞掉或递归问题。</p>
<pre><code class="language-java">Method impl = FHookTool.findMethod4Impl(editorInstance, ifaceMethod);
if (impl != null) {
  FHook.hook(impl)
      .setOrigFunRun(true)
      .setHookEnter((thiz, args, types, hh) -&gt; {/* inspect/mutate */})
      .setHookExit((ret, rt, hh) -&gt; ret)
      .commit();
}
</code></pre>
<h3>Guidance / 建议</h3>
<p>Do not hook <code>Class.forName</code> and <code>ClassLoader.loadClass</code> at the same time (recursion/deadlock risk).<br>
不要同时 Hook <code>Class.forName</code> 与 <code>ClassLoader.loadClass</code>（有递归/死锁风险）。<br>
Callbacks run on the calling thread; avoid heavy work on UI thread.<br>
回调运行在调用线程；UI 线程避免重操作。<br>
Keep rules for obfuscated targets while debugging.<br>
被混淆的目标在调试期加 keep。</p>
<hr>
<h2>Page: <strong>Hook Recipes</strong></h2>
<h1>Hook Recipes / 实战菜谱</h1>
<p>Observe first, then interfere, for stability.<br>
先观测后介入，更稳定。</p>
<h3>A. Who is querying signatures (log-only) / 谁在查签名（只打印）</h3>
<pre><code class="language-java">Method m = android.app.ApplicationPackageManager.class
    .getMethod("getPackageInfo", String.class, int.class);

FHook.hook(m).setOrigFunRun(true)
  .setHookEnter((thiz, args, types, hh) -&gt; {
    String pkg = (String) args.get(0);
    int flags  = (int) args.get(1);
    boolean askSign = ((flags &amp; 0x40) != 0) || ((flags &amp; 0x08000000) != 0);
    if (askSign) {
      String caller = new Throwable().getStackTrace()[2].toString();
      android.util.Log.d("FHook.PMS",
          "caller=" + caller + " getPackageInfo(" + pkg + "," + flags + ")");
    }
  })
  .commit();
</code></pre>
<p>If you need selective replacement, patch <code>PackageInfo</code> in <code>setHookExit</code> (ensure legal authorization).<br>
若需可选替换，可在 <code>setHookExit</code> 中构造/修改 <code>PackageInfo</code>（确保合法授权）。</p>
<h3>B. Monitor SharedPreferences writes / 监控 SharedPreferences 写入</h3>
<pre><code class="language-java">Class&lt;?&gt; EDIT = Class.forName("android.app.SharedPreferencesImpl$EditorImpl");
Method putString = EDIT.getDeclaredMethod("putString", String.class, String.class);

FHook.hook(putString).setOrigFunRun(true)
  .setHookEnter((t, a, ty, hh)-&gt;{
    android.util.Log.d("FHook.SP","putString key="+a.get(0)+" val="+a.get(1));
  }).commit();

FHook.hook(EDIT.getDeclaredMethod("apply")).setOrigFunRun(true)
  .setHookEnter((t,a,ty,hh)-&gt;android.util.Log.d("FHook.SP","apply()")).commit();

FHook.hook(EDIT.getDeclaredMethod("commit")).setOrigFunRun(true)
  .setHookEnter((t,a,ty,hh)-&gt;android.util.Log.d("FHook.SP","commit()")).commit();
</code></pre>
<h3>C. Lazy hook via ClassLoader / ClassLoader 延迟 Hook</h3>
<pre><code class="language-java">Method loadClass = ClassLoader.class.getDeclaredMethod("loadClass", String.class, boolean.class);
FHook.hook(loadClass).setOrigFunRun(true)
  .setHookExit((ret, ty, hh) -&gt; {
     if (ret instanceof Class &amp;&amp; ((Class&lt;?&gt;)ret).getName().equals("com.target.SomeClass")) {
        Method m = ((Class&lt;?&gt;)ret).getDeclaredMethod("target");
        FHook.hook(m).setHookEnter((t,a,ts,h)-&gt;{/*...*/}).commit();
     }
     return ret;
  })
  .commit();
</code></pre>
<h3>D. Activity page tracing / Activity 页面追踪</h3>
<pre><code class="language-java">Method onResume = android.app.Activity.class.getDeclaredMethod("onResume");
FHook.hook(onResume).setOrigFunRun(true)
  .setHookEnter((t,a,ts,hh)-&gt;{
    android.util.Log.d("FHook.Page", t.getClass().getName()+"#onResume");
  }).commit();
</code></pre>
<h3>E. Device fingerprint touchpoints / 设备指纹关键点</h3>
<p><code>Settings.Secure.getString(resolver, "android_id")</code> (see Quick Start); extend to other APIs as needed.<br>
参考 Quick Start 的 <code>ANDROID_ID</code> 示例；可按需扩展至其它指纹相关 API。</p>

<h3>F. Hook constructors / Hook 构造函数</h3>
<p>Constructors are called during object initialization. Hooking constructors allows monitoring instance creation, modifying initialization parameters, or even replacing the created object. This is useful for tracking instance sources, adjusting initialization states, or injecting mock objects.  
构造函数在对象初始化时被调用，Hook 构造函数可监控实例创建过程、修改初始化参数，甚至替换创建的对象，适用于跟踪实例来源、调整初始化状态或注入模拟对象等场景。</p>


```java
#### Example: Track and modify object initialization / 示例：跟踪并修改对象初始化
Take a custom class `User` with a constructor `User(String name, int age)` as an example:  
以自定义类 `User` 的构造函数 `User(String name, int age)` 为例：

import java.lang.reflect.Constructor;

// Get the constructor (use getDeclaredConstructor for non-public constructors)
// 获取构造函数（非public构造函数需用getDeclaredConstructor）
Constructor<User> userCtor = User.class.getDeclaredConstructor(String.class, int.class);

FHook.hook(userCtor)
    .setOrigFunRun(true) // Run the original constructor
    .setHookEnter((thiz, args, types, hh) -> {
        // thiz is null here (instance not created yet)
        // thiz此处为null（实例尚未创建）
        String origName = (String) args.get(0);
        int origAge = (int) args.get(1);
        Log.d("FHook.Ctor", "Creating User: name=" + origName + ", age=" + origAge);
        
        // Modify parameters (e.g., enforce age >= 18)
        // 修改参数（如强制年龄>=18）
        if (origAge < 18) {
            args.set(1, 18);
            Log.d("FHook.Ctor", "Adjusted age to 18");
        }
    })
    .setHookExit((ret, type, hh) -> {
        // ret is the created User instance
        // ret为创建的User实例
        User user = (User) ret;
        Log.d("FHook.Ctor", "Created User: " + user.getName() + ", " + user.getAge());
        
        // Optional: Replace the instance (if needed)
        // 可选：替换实例（如需）
        // return new User("Override", 20); 
        return ret;
    })
    .commit();
```

#### Key tips / 关键技巧

1. **Obtaining constructors**: Use `Class.getConstructor(Class<?>...)` for public constructors, or `Class.getDeclaredConstructor(Class<?>...)` for non-public (private/protected) ones. Remember to call `setAccessible(true)` if needed.
   获取构造函数：public 构造函数用`Class.getConstructor(Class<?>...)`，非 public（private/protected）用`Class.getDeclaredConstructor(Class<?>...)`，必要时需调用`setAccessible(true)`。
2. **thiz in enter callback**: `thiz` is `null` in `setHookEnter` because the instance hasn't been created yet. Use `args` to modify initialization parameters.
   enter 回调中的`thiz`：由于实例尚未创建，`setHookEnter`中`thiz`为`null`，可通过`args`修改初始化参数。
3. **Return value in exit callback**: The `ret` in `setHookExit` is the created instance. You can modify its properties or return a completely new instance to replace it.
   exit 回调的返回值：`setHookExit`中的`ret`为创建的实例，可修改其属性或返回全新实例进行替换。
4. **Avoid recursion**: Do not create a new instance of the same class in the constructor's hook callback (e.g., `new User(...)` in `setHookExit`), as this may trigger recursive hooks.
   避免递归：不要在构造函数的 hook 回调中创建同类实例（如`setHookExit`中`new User(...)`），可能引发递归 hook。
5. **System class constructors**: For system classes (e.g., `Intent`, `Bitmap`), ensure version compatibility. Use `FHookTool.findMethod4Impl` if dealing with proxy classes.
   系统类构造函数：Hook 系统类（如`Intent`、`Bitmap`）时需注意版本兼容，若为代理类可结合`FHookTool.findMethod4Impl`定位真实实现。

<hr>
<h2>Page: <strong>Advanced Tips</strong></h2>
<h1>Advanced Tips / 进阶技巧</h1>
<p>Resolve implementations via <code>FHookTool.findMethod4Impl(...)</code> before hooking interface/bridge/proxy methods.<br>
接口/桥接/代理方法先用 <code>findMethod4Impl(...)</code> 找到实现再 Hook。</p>
<p>Avoid recursion: don’t hook both <code>Class.forName</code> and <code>ClassLoader.loadClass</code>.<br>
避免递归：不要同时 Hook <code>Class.forName</code> 与 <code>ClassLoader.loadClass</code>。</p>
<p>Use <code>HookHandle.extras</code> to pass state from enter→exit; avoid member pollution.<br>
用 <code>HookHandle.extras</code> 在 enter→exit 传递状态，避免成员污染。</p>
<p>Hook narrowly; be cautious on high-frequency short-stack methods (reflection/logging).<br>
精准少量 Hook；对高频短栈（反射/日志）谨慎。</p>
<p>Callbacks run on the calling thread; avoid heavy work on UI thread.<br>
回调在调用线程执行；UI 线程避免重操作。</p>
<hr>
<h2>Page: <strong>Troubleshooting</strong></h2>
<h1>Troubleshooting / 故障排查</h1>
<p><strong>Class or method not found</strong> — target not loaded; use lazy hook via ClassLoader; or verify signature / add keep; specify overload types.<br>
<strong>找不到类/方法</strong> —— 目标类未加载；使用 ClassLoader 延迟 Hook；或校验签名/添加 keep；明确重载参数类型。</p>
<p><strong>Callback crash</strong> — return type must match original; validate <code>args</code> bounds and mutability.<br>
<strong>回调崩溃</strong> —— 返回值类型需与原方法一致；校验 <code>args</code> 越界与可变性。</p>
<p><strong>Jank with many hooks</strong> — narrow coverage; avoid hooking high-frequency tiny methods; sample/ratelimit if needed.<br>
<strong>大量 Hook 卡顿</strong> —— 缩小范围；避免高频短栈；必要时加采样/限速。</p>
<p><strong>JitPack build issues</strong> — check JDK/AGP/Gradle versions; see [[Installation &amp; Versioning]] and [[Build from Source]].<br>
<strong>JitPack 构建问题</strong> —— 检查 JDK/AGP/Gradle 版本；参考 [[Installation &amp; Versioning]] 与 [[Build from Source]]。</p>
<hr>
<h2>Page: <strong>Build from Source</strong></h2>
<h1>Build from Source / 源码构建</h1>
<p>Environment: JDK 17; AGP 8.1–8.6; (optional) NDK r27 &amp; CMake 3.22+.<br>
环境：JDK 17；AGP 8.1–8.6；（可选）NDK r27 与 CMake 3.22+。</p>
<pre><code class="language-bash">git clone https://github.com/Rift0911/FHook.git
cd FHook
./gradlew clean assembleRelease
</code></pre>
<p>Keep a <code>jitpack.yml</code> if you want a pinned CI environment.<br>
如需固定 CI 环境可维护 <code>jitpack.yml</code>。</p>
<hr>
<h2>Page: <strong>Changelog</strong></h2>
<h1>Changelog / 更新日志</h1>
<p><strong>2.2</strong> — Optimize register allocation; enhance stability for complex/large hooks.<br>
<strong>2.2</strong> —— 优化寄存器分配；增强复杂/大型函数 Hook 的稳定性。</p>
<p><strong>2.1</strong> — Improve wide-register pairing; fix crash in tail-only mode.<br>
<strong>2.1</strong> —— 改进宽寄存器配对；修复仅尾部模式崩溃。</p>
<p><strong>2.0</strong> — Initial public release (core Java-layer hook).<br>
<strong>2.0</strong> —— 首次公开发布（核心 Java 层 Hook）。</p>
<hr>
<h2>Page: <strong>Security &amp; Ethics</strong></h2>
<h1>Security &amp; Ethics / 安全与合规</h1>
<p>FHook is intended for <strong>educational and research</strong> purposes only; obtain authorization before testing third-party apps; avoid interfering with production systems or user data.<br>
FHook 仅用于<strong>学习与研究</strong>；测试第三方 App 前需授权；避免干扰生产系统或用户数据。<br>
You are solely responsible for risks and consequences.<br>
使用风险与后果由使用者自行承担。</p>
<hr>
<h2>Page: <strong>Sponsorship &amp; License</strong></h2>
<h1>Sponsorship &amp; License / 赞助与许可</h1>
<p>Sponsorship: Star, Issues/PRs, share experiences; for business/custom/support, contact via repo homepage or Issues.<br>
赞助：欢迎 Star、Issue/PR、经验分享；商业/定制/支持请通过仓库主页或 Issues 联系。</p>
<p>License: free for personal study/research; commercial/enterprise use must comply with repository licenses (e.g., <code>LICENSE.agent-binary</code>, Apache-2.0); repository files are authoritative.<br>
许可：个人学习研究免费；商业/企业使用需遵守仓库许可证（如 <code>LICENSE.agent-binary</code>、Apache-2.0）；以仓库文件为准。</p></body></html><!--EndFragment-->
</body>
</html>