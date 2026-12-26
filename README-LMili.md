# GSit — LMili 适配版

- 原仓：https://github.com/Gecolay/GSit （克隆时 HEAD `0ca92e3`，2026-12-09，版本 3.9.0）
- 协议：GPL-3.0，保留原仓 `LICENSE` 与署名（author: Gecolay）
- 适配基准：MiliMCL/LMili-Plugin-Template 的 universal 调度抽象
  （PlatformDetector / SchedulerAdapter，LMili 统一调度、禁止自建线程）
- GSit 上游已有 Folia 适配（`TaskService` 中央调度），本次保留 Folia 路径，
  在其前面加 LMili 分支，Bukkit 回退改走适配层。

## 改动清单（改 4 个文件，新增 9 个文件）

新增适配层 `core/src/main/java/dev/geco/gsit/lmili/scheduler/`：

- `Platform` / `Cancellable` / `SchedulerAdapter` / `PlatformDetector` /
  `BukkitSchedulerAdapter` / `FoliaSchedulerAdapter` / `LMiliSchedulerAdapter`
  自模板复制并改包名；检测顺序 LMili → Folia → Paper → Bukkit。
- 模板外新增：`SchedulerAdapter.runAsyncRepeating`（异步重复任务）及三平台
  实现；`Schedulers` 缓存持有者。
- `core/build.gradle.kts`：加 `compileOnly("io.github.xucy10:lmili-api:26.2-R0.2")`。

调度调用改走适配层：

- `service/TaskService`（全部调度的中央入口）：
  - LMili：`run` 按 entity/location/global/async 分发到
    `runForEntity` / `runAt` / `runGlobal` / `runAsync`；
    `runDelayed` 先在统一调度上延迟、再跳到实体/位置所属线程；
    `runAtFixedRate` 在统一调度上重复、每轮跳所属线程，句柄存
    `Cancellable`，`cancel` 已适配。
  - Folia（`supportsTaskFeature`）：原 entity/region/global/async
    scheduler 路径原样保留。
  - Bukkit/Paper 回退：原 `BukkitRunnable.runTask*` 全部改走适配层
    （含异步重复 `runAsyncRepeating`）。
  - `removeEntity` 的跨 region 判断加上 LMili 条件。
- `metric/BStatsMetric`：数据提交任务在 LMili 与 Bukkit 走
  `Schedulers.get(plugin).runGlobal`（原 `Bukkit.getScheduler().runTask`），
  Folia 非 LMili 时仍传 null（上游行为）。

描述文件：

- `resources/plugin.yml`：已有 `folia-supported: true`，
  新增 `mili-supported: true`。
- 新增 `resources/lmili.json`：id `gecolay.gsit`，通用插件声明
  `"mainClass":"dev.geco.gsit.GSitMain"`，trust `LOCAL`，
  dependencies `[]`，version `3.9.0`。根构建的 pluginJar 任务复制
  `resources/`（仅 plugin.yml 走模板展开），lmili.json 会进 jar。

## 已知限制（未改，如实记录）

- `mcv/*` 各版本 NMS 模块未改动；完整 pluginJar 构建依赖 paperweight
  dev bundle，未验证。
- bStats 内嵌代码自带 `ScheduledThreadPoolExecutor` 线程，未改。
- LMili 上实体/位置的延迟与重复任务是"统一调度延迟 + 跳所属线程"两段式，
  与 Folia entity scheduler 的 tick 对齐语义略有差异。

## 验证结果

- 项目构建（Gradle）未完成：wrapper 需下载 Gradle 9.9.3，Java 经代理下载
  超时（`SocketTimeoutException`）；未重试。构建命令（有网时）：
  `./gradlew --no-daemon -Dorg.gradle.jvmargs=-Xmx1g :core:compileJava`
  或完整 `./gradlew assemble`。
- javac 验证通过：core 全部 78 个源码文件，classpath 为
  paper-api 26.3.build.186-stable + lmili-api 26.3-R0.2（本地 jar）+
  WorldGuard/WorldEdit/PlaceholderAPI/GriefPrevention/PlotSquared 等
  compileOnly 依赖 jar；99 个 class，适配层 13 个 class 齐全。
- 未做 LMili 实机运行验证。
