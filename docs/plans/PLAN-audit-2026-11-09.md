---
name: plan-audit-2026-11-09
description: 3D 茶席几何缺陷（茶拨竖立/注水柱横置/壶盖小于壶口）与文档漂移审查方案，批 1~7 已全部落地。
last_updated: 2026-11-11
status: archived
---

# 审查方案 · 3D 茶席几何与文档漂移（2026-11-09）

**分诊结论**：专项优化（3D 冲泡场景单一模块 + 治理小债），不对全项目铺开。
**基线**：main `a8f1e81`，工作树干净，无 open PR；`npm run test` 45 文件 / 384 用例全过；`type-check`、`build`、`biome check`、`verify-harness` 均绿。

## 已确认问题（附证据等级）

| 编号 | 问题 | 证据 | 等级 |
|---|---|---|---|
| F1 | 茶拨是竖着的：`CylinderGeometry` 轴为 Y，`rotation="[0, 0.6, 0]"` 只给了偏航角，0.4 长的杆立在茶巾上 | `TeaBrewSceneInner.vue:888-889`；注释同处写「斜放在茶巾上」，实现与注释相反；实拍右后方立着一根细杆 | L1 |
| F2 | 注水柱横置：`rotation="[0, 0, Math.PI/2]"` 把水柱放平成水平方向，长度 2.0，摆在壶嘴与盖碗的中点，看上去是一根横贯画面的浅蓝棍 | `TeaBrewSceneInner.vue:693-697`、`sceneLayout.ts:173-177`；实拍壶与盖碗之间横着一条浅蓝条 | L1 |
| F3 | 壶盖比壶口小：壶身剖面在 (1.05,1.55) 后收口到 (0.62,1.62)，盖球半径 0.62 落在 1.62，只盖住那个收口小孔 | `latheProfiles.ts:35-37`、`TeaBrewSceneInner.vue:671-674` | L1 |
| F4 | 手只在注水/浸泡两个时刻做过视觉验证，出汤、分茶、品饮三种姿态没有实拍 | 本轮仅拍到 `g2/g3/g6` 三帧；`TeaBrewSceneInner.vue:518-528` 四个分支里另两个无图 | L3（待验证） |
| F5 | `pom.xml` 注释写「jjwt 0.12.6」，实际三处版本都是 0.13.0 | `backend/pom.xml:72,76,81,87` | L1 |

## 改法、优先级、收益、风险、验收

### F1 茶拨改为平躺（P0，几何朝向错误）
- 改法：`rotation="[Math.PI / 2, 0.6, 0]"`，前两轴先放倒再偏航；`teaPickPos` 的 y 由 1.206 降到 1.199（茶巾顶面）。
- 收益：茶拨从"插着的杆"变回躺在茶巾上的道具。
- 风险：无副作用，仅一个 mesh。回滚：单行 revert。
- 验收：`node scripts/verify-brew-desktop.cjs` 出图后目视右后方杆状物平躺；`type-check` / `build` 绿。

### F2 注水柱改为从壶嘴斜落到盖碗（P0，方向错误）
- 改法：长度从 2.0 改 0.7；`rotation` 由 `[0,0,π/2]` 改为按壶嘴→盖碗向量求得的角度（约 `-1.23` rad）；位置保持两者中点。
- 收益：入水读起来是"一道水线落进碗里"，不再是悬空横杆。
- 风险：角度写死会随 `kettlePos`/`gaiwanPos` 变动失配，改法与 F3 同批时需重算。回滚：单 mesh revert。
- 验收：同上实拍，注水阶段能看到斜向水线；无横向长条。

### F3 壶盖与壶口对齐（P1，造型失真）
两个候选：
- A（小）：只改盖——球半径 0.62→1.0、`kettleLidPos` y 1.62→1.575。改动 2 行，风险最低，但壶口收口仍在，盖沿会压到收口处，近看不自然。
- B（中）：盖 + 剖面同改——`potPts` 末两点改为 (1.1,1.55) 收口，(1.0,1.6) 口沿；盖半径 0.95 落在 1.6。更像真壶，风险是壶身轮廓比例变化，需重拍对比。
- 推荐 A 先落地、B 作为外观二选；两案都要求实拍对比再过。
- 验收：盖沿与口沿贴合，无缝隙、无穿模。

### F4 补齐手部姿态证据（P1，验证缺口）
- 改法：不预改代码，先用 `.tmp/brew-hand-1109/probe-pour.cjs` 抓到出汤/分茶/品饮三帧，再决定要不要调 `pourOut` / `fairnessPour` / `drink` 三个目标点。
- 判据：三帧里手与器物无交叠、无悬空。未拍到之前不改这三个坐标。

### F5 注释与实现同步（P2）
- 改法：`pom.xml:72` 注释改为 `jjwt 0.13.0`。
- 验收：`grep -n "jjwt 0.1" backend/pom.xml` 只剩 0.13.0。

## 拒绝清单
- 拆 `TeaBrewSceneInner.vue`（887 行）：此前已评估否决，属于为拆而拆；本轮问题都是几何数值，与文件大小无关。
- 引入 3D 模型资产替换程序化几何：与「零依赖 + 不加资产」的既有约束冲突。
- 升级 onnxruntime / uvicorn / Spring Boot：与本次审查目的无关，且大版本升级需独立一轮。

## 假设登记
H1：壶盖悬浮感来自盖径小于口沿，而不是光照或阴影。——待 B 案落地后实拍核销。
H2：手在出汤/分茶姿态下与器物的相对位置可接受。——待 F4 取证核销。
H3：茶拨只影响观感，不影响任何交互与状态。——读码确认它无 ref、无事件绑定，视为已证实（L1）。

## 下一步
批 1 = F1 + F2（两个几何朝向错误，一个提交）；批 2 = F4 取证后按结果决定是否动；批 3 = F3 按 A/B 选一；批 4 = F5。

## 执行记录

### 批 1（F1 + F2）· 已落地
- F1：`TeaBrewSceneInner.vue:888` 旋转改 `[0, 0.6, Math.PI/2]`（先绕 Z 放倒、再绕 Y 偏航），`sceneLayout.ts:120` 的 y 由 1.206 抬到 1.211（=茶巾顶面 1.199 + 杆半径 0.012）。改前改后同机位 A/B：改前立着一根竖直细杆，改后不再出现（`z-before-pick.png`）。
- F2：原实现把 2.0 长的水柱固定转 90° 平放，且位置取「壶壶坐标 + 0.5/0.3」的近似中点，水线既横又接不上壶嘴。改为每帧按茶壶世界矩阵取真实壶嘴端点（`SPOUT_TIP_LOCAL`），落到碗口中心，长度与倾角随实际位置重算（`TeaBrewSceneInner.vue:494-508`）。同时注水时把壶抬 0.16、手随抬同高度，否则壶嘴低于碗沿、水线只能向上流。
- 取证中两次自我否证：①先写成 `-atan2(dx, -dy)`，符号反了，水线朝上穿过盖钮（`zoom2.png`）；②怀疑浅蓝长条是水线，把水线隐藏后长条仍在，证明那是壶嘴的高光（`desktop_lake-rain.png`），再才定位到真正的横置水柱。
- 验证：`type-check` ✓、`build` ✓（precache 137）、`biome check` 2 文件 ✓、`npm run test` 384 通过、`verify-harness` ERRORS []、`verify-brew-desktop` / `verify-brew-mobile` 三皮肤出图。

### 批 1 遗留（登记待办，未动）
- F6（新发现，P1）：注水时盖碗盖仍盖着，水线落在盖上而不是碗里。真实醒茶要先把盖揭开，需要盖的一次性位移演出，属另一批。
- 手在注水时为孤立手掌（无小臂），位在壶柄外侧有可见间隙；补小臂属造型级改动。

### 批 2（F3 壶盖）· 已落地
- 根因确认：`latheProfiles.ts` 壶身收到 `(1.05,1.55)` 后再收口到 `(0.62,1.62)`，而盖球半径正好 0.62 落在 1.62，只盖住收口小孔，实拍像盖悬在口上。
- 改法走 A 案（只改盖、不动壶身剖面）：盖径 0.62 → 1.06（略大于壶口 1.05）、`kettleLidPos` y 1.62 → 1.55 落在壶沿；盖面 `scale [1,0.35,1]` 压扁成浅穹顶（半径放大后原球面会鼓成蘑菇，首拍 `z-lid.png` 即此证）；`knobPos` y 1.78 → 1.82 让壶钮露出盖顶（`z-lid2.png`）。
- 验证：`type-check` ✓、`biome` ✓、桌面 1440 放大对照（盖沿压住壶口、穹顶扁平、钮可见）。

### 批 3（F5 pom 注释）· 已落地
- `backend/pom.xml:72` 注释「jjwt 0.12.6」改为 0.13.0，与 L76/81/87 三处实际版本一致；只改注释，不动依赖。

### F4 取证结果（部分核销）
- 出汤姿态已取证：第 2 泡完成帧里碗盖被翻开斜落茶盘、手在盖碗左侧之外，未见穿模（`hand3/out-02.png`）；第 2 泡注水帧手在壶柄外侧、水线斜落进碗（`out-06/09.png`）。
- 分茶 / 品饮两个姿态在自动化流程里没落到 3D 场景：第 3 泡出汤后页面已切到 `/taste` 品鉴表单（`late-00/04.png`），因此这两姿态仍为未验证，H2 未核销。
- 顺带发现未判定项：`out-02` 帧里茶盘右外侧悬着一块浅色木片（疑似茶则落位），与既有茶则动画有关，未登记编号。

## 收口状态（2026-11-09）
- 已合并：#254 方案、#255（F1+F2）、#256（F3）、#257（F5）。main `dfd2f7a`，工作树干净，Pages 部署 success。
- 回归：`type-check` ✓ / `build` ✓（precache 137 entries 4678.97 KiB）/ `npm run test` 45 文件 384 用例全过 / `verify-harness` ERRORS [] / `audit-redlines` ERRORS []。
- 未做：手补小臂、F4 的分茶与品饮姿态取证、依赖升级（onnxruntime 1.20→1.31、uvicorn 0.30→0.54、Spring Boot 3.5.3→4.1.2 受 spring-ai 阻塞）。
### 批 4（F6 注水揭盖 + 壶钮）· 已落地
- 根因：`anim.pourWater` 从未参与盖子位姿，`lidPosition` 只跟 `anim.steep` 走，注水时盖正压在碗口中央，水线打在盖面上。
- 改法：`lidPosition` 增加 `pour = smoothstep(anim.pourWater.value)` 项——局部 x `0.58*pour`、y `+0.06*pour`；新增 `lidRotation`（TresJS 只接受数组，塞 Vector3 会报 `Cannot assign to read only property 'rotation'`，实测踩过），倾角 `-0.5*pour`，让盖左沿搭在碗沿上、碗口让开。位移/倾角都在盖碗局部坐标（scale 0.24），数值是世界的 4 倍。
- 壶钮 `knobPos` y 1.82 → 1.84，盖顶小凸起更明确。
- 验证：注水帧 `z2-lid02.png`（盖斜搭碗沿、水线进碗口、茶叶可见）；`type-check` ✓ / `build` ✓（precache 137）/ `npm run test` 45 文件 384 用例 ✓ / `biome` ✓。
- 茶拨不变：红色探针 + 放大证明它被水盂挡住（`z-pick-red2z.png`），挪坐标只会破坏「茶拨在茶巾上」的落位，故保留原位；用户在默认机位看不见属遮挡而非悬空。
### 批 5（手补小臂）· 已落地
- 旧版 `handBuilder.ts` 只有腕口一圈布袖（高 0.08），镜头里读成「一只悬空的手掌」。
- 改法：腕口收到 0.07，随后接一段 0.34 长、半径 0.088→0.105 的小臂（同深靛蓝布），轻微后倾 0.12 rad，让袖形从腕口连续延伸到画面下缘一带。
- 验证：注水帧 `z-arm.png`（掌—腕—袖连续，无断开）；`type-check` ✓ / `biome` ✓ / `build` ✓（precache 137）/ `npm run test` 384 用例 ✓ / `verify-harness` ERRORS []。
- 残留：小臂末端仍在画面内收口（不是从画面外伸入），近距放大可见袖口截面；要彻底解决得连相机机位一起调，属下一批。
### 批 6（后端依赖升级）· 已落地
- `backend/requirements.txt`：uvicorn 0.30.0 → 0.54.0。验证在本地 venv 实测：`pip install uvicorn==0.54.0` 后 `pytest tests -q` 45 passed / 3 skipped，并真起服务 `python -m uvicorn main:app --port 8123`，`GET /health` 返回 200，启动日志无报错。
- `backend/pom.xml`：onnxruntime 1.20.0 → 1.31.1（同步改 L128 注释里的版本号）。`mvn -B -q -DskipTests compile` 通过。
- 未测：onnxruntime 运行时行为（Docker 已停，Testcontainers 跑不了本地 mevn test），以 CI 的 Spring Boot Maven job 为准；uvicorn 的 gunicorn `UvicornWorker` 路径在 Windows 上无 fcntl 无法本地验证（POSIX 专属，属环境限制而非不兼容）。

### F4 取证补充（H2 仍未核销）
- 出汤后进入 DONE 段（`done/d-01.png`：第 2 泡 4s 完成、公道杯有茶、手在盖碗右侧），但「自动续水」下 DONE 只停留约 1-2 秒就自动进下一泡（`done/d-12.png` 已是第 2 泡 5s 浸泡），期间公道杯未倾斜、品茗杯仍是空的。
- 结论：分茶 / 品饮姿态在自动化流程里拿不到帧，H2 未核销；要取证需让 DONE 段停住（改状态机）或单测里直接驱动 `useBrewAnimation`，属另一批。

### 批 7（治理小债复核 + 分茶/品饮状态通路测试）· 已落地
- 两项此前登记的小债经复核不成立，不改代码：
  - `scripts/audit-skill-tooling.cjs:13` 的用法注释本就写着 `[--write | --check]`，不存在缺 `--check`。
  - `TeaDragDrop.vue` 并未被覆盖率配置排除（`vitest.config.ts:33` 只排 spec / test / data / main.ts）；真实情况是它在 `src/` 内零引用（只在文档里被提到），属死代码。按 AGENTS §5「已有死代码不删，提一句即可」，保留不动，是否删除待拍板。
- 新增 `src/composables/__tests__/useBrewAnimation.spec.ts`（6 例）：READY 不自动注水、拖拽 override 接管、STEEPING 三路同步到位、出汤中只推进 pourOut、出汤结束后分茶接管且品饮在分茶过 70% 后才起、damp 帧率无关性。
- 意义：H2 的「分茶→品饮」状态通路从此有确定性证据（此前只有「拿不到帧」的否定结论）；画面帧仍缺，仍需 DONE 段停住才拍得到。
- 验证：`npx biome check` No fixes applied；`npm run test` 390 用例全过（原 384 + 6）。
