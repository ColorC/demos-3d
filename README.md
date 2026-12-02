# demos-3d

3D 网页游戏演示，Unity WebGL 构建产物。仓库里只有构建结果和加载页，不含工程源码。

## 灵山飞驰（`lingshan-kart/`）

在线试玩：<https://colorc.github.io/demos-3d/lingshan-kart/>

操作：↑ / W 加速，↓ / S 刹车（配合方向键漂移），← → / A D 转向，空格 御风（消耗灵气冲刺），R 换一条灵脉，Enter 开始。网址加 `?seed=12345` 可以指定灵脉种子。

### 原始工程与许可

- 基于 Unity 官方 **Karting Microgame** 模板 5.0.1（`com.unity.template.kart`，源仓 Unity-Technologies/microgame-karting）。
- 许可：Unity Companion License（https://unity3d.com/legal/licenses/Unity_Companion_License），允许在 Unity 工程中修改并发布构建产物。模板附带的第三方资源按其 ThirdPartyNotice 声明使用。
- 引擎：Unity 2021.3 LTS，Universal Render Pipeline 12，Cinemachine，TextMeshPro，ProBuilder。

### 改了什么

1. **东方仙侠换皮（AIGC）**
   - 地面、石板路、山石、漆木：生成的无缝贴图，配自写的风格化三向投影着色器（顶面草地、侧面山岩，柔和明暗与轮廓光）。
   - 天空：晨曦、暮霞两张全景天空盒，太阳 / 月亮方位与平行光、雾色、环境光一致。
   - 标题字、主视觉、加载图、HUD 图标（沙漏、旗、灵珠、符箓）都是生成图。
   - 灵门（牌坊）和石灯笼两件道具：先生成正面概念图，再用图生 3D 得到带贴图的模型，换进赛道。
   - 后处理统一调色：Bloom、ACES、色彩平衡、暗角。车身、角色、树木、分道线重新配色。
2. **按种子程序生成赛道内容**
   - 同一条环形赛道上，灵门位置（间距、左右偏移）、符阵加速带、灵珠串、路中灯笼障碍、弯道外侧漆木护栏、路边灯笼、树木、浮空岛都由种子决定；种子奇偶决定晨曦 / 暮霞。
   - 种子显示在标题、比赛 HUD 和结算页上；可以换种子，也可以「再战此脉」重跑同一种子。
3. **玩法与手感**
   - 原玩法是限时内碰到 3 个检查点。现在是两圈内**依次**穿过全部灵门，每过一门加时间，时间耗尽即失败；终点灵门单独提示。
   - 灵珠蓄灵气，空格「御风」冲刺；路上的符阵自动加速。
   - 过门顿帧、碰撞震屏与闪屏、加速时视野拉伸与速度线、拖尾粒子、倒计时、飘字、结算统计（用时、灵门、灵珠、御风次数）。
   - 帧率偏低时自动降渲染分辨率、阴影和后处理。
   - 去掉了模板的教程和训练场景，界面文字全部中文化并精简。

### 第三方署名

- Karting Microgame 模板及其美术、音效：Unity Technologies，Unity Companion License / 模板 ThirdPartyNotice。
- 字体：思源黑体、思源宋体（Noto Sans SC / Noto Serif SC），SIL Open Font License 1.1，只包含游戏用到的字符子集；模板自带 Roboto（Apache-2.0）、Liberation Sans（SIL OFL）。
- 生成内容：贴图、天空、标题字、主视觉、图标用豆包 Seedream 生成；灵门、灯笼模型用 Tripo 图生 3D 生成。
