# chained-together飞行模组
# ChainedFly — Chained Together 飞行模组

按 **F7** 开关游戏自带的 `FLY MODE`（飞行模式）。开启后游戏画面顶部会显示 `FLY MODE` 标识。

## 使用方法

1. 启动游戏并进入关卡（已在大厅/读图中也可以，进入关卡后会自动绑定角色）。
2. 回到游戏窗口，按 **F7** 开启飞行；再按一次 **F7** 关闭。
3. 开启后：鼠标控制视角，**W** 前进；把视角抬高后按 **W** 会向上飞。松开按键会停在当前高度。
4. 关闭后恢复正常重力，角色会落回地面。

F7 只在游戏窗口位于前台时响应。

## 安装

推荐在解压目录中运行安装脚本，它会自动定位游戏目录、校验哈希并复制文件：

```
powershell -NoProfile -ExecutionPolicy Bypass -File install.ps1
```

也可以手动把 `dist\xinput1_3.dll` 复制到游戏可执行文件所在目录（与 `ChainedTogether-Win64-Shipping.exe` 同目录）：

```
例如 D:\SteamLibrary\steamapps\common\ChainedTogether\ChainedTogether\Binaries\Win64\
```

也可以通过注入器动态加载，无需修改游戏目录：

```
tools\inject.exe <游戏进程PID> dist\xinput1_3.dll
```

两种加载方式最终加载的是同一份 DLL，任选其一即可，不要同时使用。推荐把 `xinput1_3.dll` 放到游戏目录自动加载；若已在用不冲突的 XInput 代理文件，再用上面的注入器方式。

卸载时运行 `uninstall.ps1`（同样支持 `-GameDir` 指定目录）；脚本只会删除与本模组哈希一致的 `xinput1_3.dll`，不会误删其他模组。

## 运行日志

日志写在模块所在目录的 `ChainedFly.log`。生效时依次出现：

- `signature OK: tick=... ProcessEvent=...`
- `hook: tick hook installed; press F7 in game to toggle flight`
- `reflection ready`
- 按 F7 后：`hotkey F7: fly ON` / `apply: pawn=... SetFlyMode(true) -> FlyMode field=1`

## 已验证范围

- 2026-12-24 在本机当前游戏版本（主菜单显示 v1.12.15）的单人训练关卡中实测：直接放置 `xinput1_3.dll` 自动加载即可工作；F7 开启后 HUD 出现 `FLY MODE`，日志显示 `SetFlyMode(true) -> FlyMode field=1`；角色在高空松键保持悬停，抬高视角 + W 可爬升；再按 F7 后 HUD 标识消失、日志显示 `SetFlyMode(false) -> FlyMode field=0` 并恢复下落。
- 只绑定本地玩家角色，不修改游戏 exe、存档或其他模组文件。
- 尚未在多人联机（主机/客户端）中实测；游戏更新后若地址或特征变化需要重新适配。

## 目录结构

- `src\main.cpp` — 模组源码（UE 反射定位 + 引擎 Tick 钩子 + XInput 代理）
- `src\xinput_proxy.def` — 导出表
- `build.ps1` — 构建脚本（输出 `dist\xinput1_3.dll`）
- `dist\xinput1_3.dll` — 当前构建产物
- `tools\inject.cpp` / `tools\inject.exe` — 备用注入器
- `third_party\minhook-master` — MinHook（BSD 2-Clause）
- `install.ps1` / `uninstall.ps1` — 安装与卸载脚本
- `SHA256SUMS.txt` — 包内文件的 SHA-256 校验值

重新构建：

```
powershell -NoProfile -ExecutionPolicy Bypass -File build.ps1
```
