# 作者反馈修复与验证记录

日期：2026-12-01。用户已确认本地测试并授权推送。修复分别提交到完整维护分支及 PR #2、#3 对应的功能分支。

## PR #2：Conda 运行库

- `tools/conda_runtime.py` 仅选择 Python stable ABI、OpenSSL、libffi、VC runtime 明确家族，不再收集整个 Library/bin。
- 同名 DLL 优先采用当前 Python 环境根目录版本，避免根目录与 Library/bin 重复装入同名文件。其余传递依赖仍由 PyInstaller 分析。
- 正常 Python 未找到 Library/bin 时不额外收集。
- 两项测试验证排除 MKL/FFmpeg/Qt 等非指定文件、根目录优先、去重以及普通 Python 行为。
- 本机完整构建成功：`dist_test_review/HexHelper.exe`。检查归档包含 libssl/libcrypto/libffi，未发现 MKL/avcodec/avformat。构建成功不等于已完成安装包启动或游戏实测。

## PR #3：演示与 Esc

- 将触发控制改成明确 source，画面识别结果不能改变快捷键控制的显隐。
- 恢复“演示”事件；演示显示状态可跨轮询持续，也不因客户端窗口获得焦点而被下一次轮询关闭。
- Esc 清除单击模式计时和演示固定显示，结束解锁固定显示；按住模式抑制重新打开，直到松开后重新按键。
- 修正此前把 demo 关闭事件无效写成正确结果的测试。新增演示打开/关闭、客户端焦点、按住/单击两种模式 Esc 与后续轮询测试。

## 分层窗口验证

- 生产 `winfx.overlay_style` 暂不变更：互动不透明窗口无需强加 LAYERED，半透明窗口保留 Qt 自行管理的 LAYERED。
- 使用 Windows 原生 Qt 平台，分别测试 overlay_safe 开/关的锁定、解锁拖动、再锁定六种状态。
- 六种状态均可见；不透明解锁时 LAYERED 为 false，半透明解锁时仍为 true；TRANSPARENT 随锁定状态正确切换。
- 截图采用测试背景上的面板区域，产物位于 `data/previews/review-local/`；测试窗口临时允许截屏，生产截屏排除设置未改变。
- 直接截取分层窗口句柄得到空图，最终改用面板对应屏幕区域验证桌面合成结果，避免把捕获限制误判为不可见。
- 上述自动化验证不等于游戏内实测。用户另行完成两种模式的游戏内锁定、解锁拖动、重新锁定测试，确认未消失、仅有按键正常显隐，并已上传 [实测截图与拍屏](https://github.com/steampunkboy666/Hex-helper/pull/3#issuecomment-7303703898)。

## 本轮检查

- 两项 DLL 选择测试、12 个相关回归脚本、六种原生显示状态检查通过。
- 完整 PyInstaller 构建完成，归档必要库检查通过；未发布安装包。
- `git diff --check` 通过。用户确认后向对应功能 PR 推送更新，不合并 PR 或发布新安装包。

## 防闪烁开关

通用设置新增防闪烁开关，保存并立即更新游戏与预览面板。通过重建原生句柄切换透明背景，保留锁定状态；新增测试验证双向切换、透明属性和预览同步。关闭防闪烁时沿用截图排除，游戏内实测采用手机拍屏。
