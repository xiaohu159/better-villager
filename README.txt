更好的村民 Better Villager 1.0.0-beta 源码包
================================================

版本：NeoForge 1.21.1 / 1.0.0-beta

目录结构：
  src/        Java 源码（com/qingsong/bettervillager/...，含全部本模组修改过的源码）
  base/       资源与元数据（assets/、META-INF/neoforge.mods.toml、data/ 等未改动资源）
  build.args  本机 javac 编译参数示例（路径指向制作环境 _work27 目录，可按实际位置调整）

说明：
- 成品模组为同目录下的 bettervillager-neoforge-1.21.1-1.0.0-beta.jar。
- 编译时需要 NeoForge 1.21.1 依赖与 JDK 21；src 中为可直接编译的 Java 源文件，
  base 中存放资源文件，编译产物与 base 合并后打包为 jar。
- 本版本包含全部既有功能与修复：施工卡住层自动修复、自上而下挖掘/铺路挖掘规则、
  首次开工确认弹窗、绿宝石/材料建造与埋地选项、无上限且按 UUID 去重的多人分配、
  撤回村民传送回殖民方块/市政方块、解除契约/解雇时解除悬停浮空恢复重力等。
