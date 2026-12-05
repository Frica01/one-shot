# ONE SHOT · GENESIS FINAL · 意犹未尽

> GitHub Pages 试玩发布接力：用户已明确授权同步到公开仓库 Frica01/one-shot 并部署预览。保持 v0.7 功能冻结；下列历史不自动部署/不创建远程仓库的描述为当时状态。入口提交 33ca912530b51d1e9ea7bc4f64a9f824624ad47e，HTML SHA256 39567fd98a6adb57ebcd09d9df97d0b074f3052b9124523ac409e302fe755b36。Pages 状态待确认。仓库本轮仅同步可运行 HTML 和交接文档；原测试脚本、history/、evidence/ 及全部失败证据仍保留于完整交付包 one-shot-genesis-final-source.zip，并未上传至公开仓库。引用这些路径时请恢复该包，不得将缺失证据视为通过。非正式发布，不新增功能、不打 APK。

当前为 v0.7 最终独立试玩候选（保留界面版本标识及 OS1 规则），新功能冻结。遵循 Game Dev Studio V5.0、craft-playtest、craft-state-online、craft-performance。用户只负责玩家反馈，开发决策自主；不增无尽、角色、机关、强化、养成或服务器，不打 APK、不自动部署、不创建远程仓库。保持竖屏单指、离线六球、三角色/三模式/五机关/六机缘/14音效。历史 v0.7 及证据见 history/genesis-vi/，旧版完整档案保留。

## 本轮变更
仅修复经典纪录读取边界：Infinity 等非安全整数、负数回退为0，正常整数及旧键保留，玩法/随机/物理/音频/CSS 不改。`test_storage.cjs` 对父版复现失败，候选通过；模拟重载正常、旧纪录不变。候选 SHA256 见 evidence/source-sha256.txt。仅 HTML 为运行所需，未正式发布。开发冻结不等于全部验收完成。

## 真实证据
- `node --check` 通过；`node test_physics.cjs` 135局810发，45种角色+双强化组合，最多5球，报告与 VI 逐字节一致。`node test_modes.cjs` 3关物理解、24对重放288发，报告与 VI 逐字节一致。模式纪录隔离通过模拟存储。
- `python test_modes_browser.py` 通过：三关触控清场/重开，双 Chromium 上下文同码同操作12220分，四视口、待选重开、切回经典通过，0页面错误。`python test_audio.py` 通过：14类PCM、静音/失焦/重开、12声部、220/80粒子预算及减少动态专项。音质真人评价未做。
- `python test_browser.py` 两次退出1，三角色六球、机缘、结算及四视口在失败之前均完成；首次320x568机缘 tap 后弹窗未消失；复跑机缘触发 click 并通过，但待选重开仅 pointerdown/up、无 click。保留两次失败日志，不声称全套通过。独立真实时间（非虚拟时钟）的 `test_small_real.py` 经典与好友第三个选项通过；`test_small_reset_real.py` 经典待选重开捕捉 pointerdown/up/click，恢复六球。未确认偶发漏 click 属于游戏还是自动化，留真机复查，不为未确认缺陷修改代码。
- `python test_final_offline.py` 通过断网 Chromium 页面注入原样 HTML，真实时间71.36秒两局12发、均12220分、无外网请求/页面错误；4272帧样本，分局P95 16.8/16.7ms，P99均16.8ms，最大66.7/50ms，>50ms共1帧。短时桌面无头浏览器样本，不等于长时或真机性能。实际文件导航受 ERR_BLOCKED_BY_ADMINISTRATOR 拦截，set_content 替代载入；localStorage 访问被拒，跨真实刷新未验收。未做物理设备、人耳听感、跨引擎确定性、系统剪贴板、分钟级以上长时/发热及真人乐趣验收。好友模式诚信竞技，无服务器防作弊。VI 无尽评估沿用，不发布。

## 交付及后续
冻结新增功能，交付独立 HTML 试玩候选及源码/历史/证据包。正式收官以真人反馈和未闭合验收为准，不宣称所有门禁通过。后续仅处理确认缺陷；设备允许时检查实际打开文件、持久化、触控机缘与待选重开、音效及连续多局。测试失败保留，不原样反复刷绿。
