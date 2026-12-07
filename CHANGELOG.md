# Game01 礼包开发工具集版本日志

## 1.0.16 · 2026-12-07

- Binder 生成及 PlayMode 验收前检查礼包和入口预制体已配置的 Image 精灵与 RawImage 纹理。无法解析时报告预制体、节点和字段。 [Issue #15](https://github.com/yyhtc2-ai/AIgame-tools/issues/15)
- Windows 完成 85 项 Python 回归。Unity 2022.3.62f3c1 在独立 Preview 复现白块和六处丢失引用，恢复原美术及运行时奖励图标绑定后，入口和三张原生弹窗中对应控件均恢复。 [1.0.16 发布包](https://github.com/yyhtc2-ai/AIgame-tools/releases/tag/game01-gift-v1.0.16)

## 1.0.15 · 2026-12-07

- 新增 qa-coverage，可从安装包生成 Python 语句和分支覆盖率及用例数。 [Issue #14](https://github.com/yyhtc2-ai/AIgame-tools/issues/14)
- 本机完成 85 项回归并实际生成报告，语句覆盖 43.52%，分支覆盖 38.36%。 [1.0.15 发布包](https://github.com/yyhtc2-ai/AIgame-tools/releases/tag/game01-gift-v1.0.15)

## 1.0.14 · 2026-12-07

- 新增 reading-plan，按阶段和专题列出随包指南及 UTF-8 字节数。 [Issue #13](https://github.com/yyhtc2-ai/AIgame-tools/issues/13)
- 本机验证导表实现场景列出 5 个文件、33,630 字节，85 项回归通过。 [1.0.14 发布包](https://github.com/yyhtc2-ai/AIgame-tools/releases/tag/game01-gift-v1.0.14)

## 1.0.13 · 2026-12-07

- 两份插件清单均使用 AIgame-tools 官方仓库作为项目首页。 [Issue #12](https://github.com/yyhtc2-ai/AIgame-tools/issues/12)
- 已核对本机两份清单，Plugin Eval 的首页缺项已消除，83 项回归通过。 [1.0.13 发布包](https://github.com/yyhtc2-ai/AIgame-tools/releases/tag/game01-gift-v1.0.13)

## 1.0.12 · 2026-12-07

- 截图的只读探针会等待未就绪的渲染状态，持续异常时返回 Canvas、相机和图层诊断。 [Issue #11](https://github.com/yyhtc2-ai/AIgame-tools/issues/11)
- Windows 安装包通过预检和 83 项回归，本次回归覆盖稳定命中与持续异常。 [1.0.12 发布包](https://github.com/yyhtc2-ai/AIgame-tools/releases/tag/game01-gift-v1.0.12)

## 1.0.11 · 2026-12-07

- 识别第二种明确的 Unity 实例选择拒绝并重新发现同一工程。保留工程核对和含糊应答的处理边界。 [Issue #10](https://github.com/yyhtc2-ai/AIgame-tools/issues/10)
- 本机安装包通过预检和 82 项回归。 [1.0.11 发布包](https://github.com/yyhtc2-ai/AIgame-tools/releases/tag/game01-gift-v1.0.11)

## 1.0.10 · 2026-12-07

- 单笔模拟购买按封存商品价格或显式用例金额核对回执，与多笔用例共用金额断言。 [Issue #9](https://github.com/yyhtc2-ai/AIgame-tools/issues/9)
- 已安装的 Windows 包通过项目预检及 79 项 Python 回归。 [1.0.10 发布包](https://github.com/yyhtc2-ai/AIgame-tools/releases/tag/game01-gift-v1.0.10)

## 1.0.9 · 2026-12-07

- 通用 PlayMode 在等待入口前检查礼包是否已成功装配，并报告礼包 ID、周期 ID、配置起止秒、装配副本及字段错误。[Issue #8](https://github.com/yyhtc2-ai/AIgame-tools/issues/8)
- 本机 Unity 验证了合法时窗、漏传 UTC 字段、缺失结束时间、起止相等及相邻有效礼包保留。77 项自动回归通过。[1.0.9 发布包](https://github.com/yyhtc2-ai/AIgame-tools/releases/tag/game01-gift-v1.0.9)

## 1.0.8 · 2026-12-07

- Windows 后台 Preview 设置固定的 1080×1920 Game View 渲染目标，并回读 Screen、UIRoot、UI 相机和图层遮罩。[Issue #7](https://github.com/yyhtc2-ai/AIgame-tools/issues/7)
- 本机私有桌面在同一 Unity 进程及小窗口中由 1008×708 恢复到原生 1080×1920。主界面与设置截图尺寸、按钮射线和实际设置点击通过，随包 76 项回归通过。[1.0.8 发布包](https://github.com/yyhtc2-ai/AIgame-tools/releases/tag/game01-gift-v1.0.8)

## 1.0.7 · 2026-12-07

- 通用 PlayMode 新增 `e2e run-orders`，逐项执行清单中的用例。多订单配置逐笔核对金额、奖励、订单事实、回执和限购余额，并支持奖励面板复用按钮。[Issue #4](https://github.com/yyhtc2-ai/AIgame-tools/issues/4)
- 本机 Unity Editor 以两个隔离账号各模拟购买 3 笔圣诞礼包，每笔 30.00 USD、1000 金币。超限、跨日、重登与账号隔离通过，随包 75 项回归通过。[1.0.7 发布包](https://github.com/yyhtc2-ai/AIgame-tools/releases/tag/game01-gift-v1.0.7)

## 1.0.6 · 2026-12-07

- 冷启动诊断保留正在进行的导入阶段。PlayMode 应答失联时按同一工程、PID 和创建时间重连，模拟支付应答失联时复查订单与到账结果。[Issue #2](https://github.com/yyhtc2-ai/AIgame-tools/issues/2)
- 本机 Unity 实测初始等待到期后续接同一进程，以及 PlayMode 应答失联后的状态恢复。启动故障与模拟支付回放通过，随包 71 项回归通过。[1.0.6 发布包](https://github.com/yyhtc2-ai/AIgame-tools/releases/tag/game01-gift-v1.0.6)

## 1.0.5 · 2026-12-07

- 独立 Preview 支持封存的 Gift、GameController、Drop 和测试 Iap 批次。装载前核对配置来源、既有行和测试商品，预热会检查 Unity 已编译补充输入包。[Issue #3](https://github.com/yyhtc2-ai/AIgame-tools/issues/3)
- 本机 Codex 从团队安装包安装并核对两份发布 ZIP。Unity 逐条读回 8 张表，通过只读预检并拒绝写入请求，随包 69 项回归通过。[1.0.5 发布包](https://github.com/yyhtc2-ai/AIgame-tools/releases/tag/game01-gift-v1.0.5)

## 1.0.4 · 2026-12-07

- Windows 后台 Preview 在 MCP 就绪前支持受管中断。恢复会归档该副本的资产索引，保留依赖包缓存，并核对新实例身份。[Issue #1](https://github.com/yyhtc2-ai/AIgame-tools/issues/1)
- 本机 Codex 从团队安装包安装，并逐文件核对安装缓存与两份发布 ZIP。Unity 实测拒绝未授权目标、受管退出、同副本重连及正常关闭，随包 67 项回归通过。[1.0.4 发布包](https://github.com/yyhtc2-ai/AIgame-tools/releases/tag/game01-gift-v1.0.4)

## 1.0.3 · 2026-12-07

- 工作簿合并后校验单元格，按业务主键核对已有导出行。只允许新增的页签会拒绝已占用主键，诊断可定位错误枚举和缺失旧值。[Issue #6](https://github.com/yyhtc2-ai/AIgame-tools/issues/6)
- Windows 11 虚拟机用原生 Codex 安装公开 ZIP。文本等号和旧行保留，三种无效输入均被拦截。[1.0.3 发布包](https://github.com/yyhtc2-ai/AIgame-tools/releases/tag/game01-gift-v1.0.3)

## 1.0.2 · 2026-12-07

- 开放 `run.cmd export --offline`，在 Unity Editor 未运行时完成 Game01 与 Game01Art 双端导表并封存产物。[Issue #5](https://github.com/yyhtc2-ai/AIgame-tools/issues/5)
- Windows 11 虚拟机使用原生 Codex 安装本版本的 ZIP。双端导表退出码为 0，成功封存一份批次。[1.0.2 发布包](https://github.com/yyhtc2-ai/AIgame-tools/releases/tag/game01-gift-v1.0.2)

## 1.0.1 · 2026-12-03

- 提供团队安装包及独立插件包。[1.0.1 发布包](https://github.com/yyhtc2-ai/AIgame-tools/releases/tag/game01-gift-v1.0.1)
