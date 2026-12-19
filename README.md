# Arcade150

**150 款可离线游玩的迷你游戏合集 · Windows x64**

63 款基础游戏（60 款 C++ 内置游戏 + 3 款 Unity 基础游戏）＋ 87 款独立 Unity 联机游戏。

*150 offline-playable mini games for Windows x64 — 63 base games plus 87 LAN multiplayer Unity titles.*

> 请到本仓库的 **Releases** 页面下载可执行版本。本仓库不发布正版器、私钥或任何授权生成工具。

## 游戏内容

- **150 款游戏，一个入口**：主程序统一列出并启动全部游戏。
- **63 款基础游戏**：60 款内嵌 C++ 游戏 + 3 款 Unity 游戏。
- **87 款联机游戏**：每款都是独立 Unity 程序，支持单人 AI 与局域网联机。
- **矢量 / 非矢量画面切换**：联机游戏可在矢量画面与非矢量画面间切换（F2 或界面按钮，选择会保留）。
- **离线可玩**：单机游戏不需要网络；联机游戏只通过本地局域网通信，不需要账号。
- **两种交付方式**：未激活便携 ZIP，以及签名的 MSIX 安装版。

## 下载 v1.0.0

打开本仓库的 **Releases** 页面，下载对应版本的全部分卷。由于 GitHub 单个附件限制为 2 GiB，大文件被拆成 `.partNNN` 分卷，**必须下载全部分卷并按下文合并**。

| 版本 | Release 分卷 | 说明 |
| --- | --- | --- |
| 未激活便携版 | `Arcade150-1.0.0-win-x64-unactivated.zip.part001`、`part002` | 解压即用；需要把自己的签名 `license.dat` 放在根目录 |
| MSIX 安装版 | `Arcade150.YB_1.0.0.0_x64.msix.part001` … `part004` | 已签名并内置授权；安装前需信任 CN=YB 公共证书 |

Release 附件另包含 `Arcade150.YB.CodeSigning.cer`（公共证书）、`SHA256SUMS.txt` 和 `release-manifest.json`。

### 合并未激活便携版

```cmd
copy /b Arcade150-1.0.0-win-x64-unactivated.zip.part001+Arcade150-1.0.0-win-x64-unactivated.zip.part002 Arcade150-1.0.0-win-x64-unactivated.zip
```

合并后的文件 SHA-256：

`7648C6E69EB7299655BE33D6DF39BFBBF1B592FABAA6CBA407826AC5ABBB090A`

### 合并 MSIX 安装版

```cmd
copy /b Arcade150.YB_1.0.0.0_x64.msix.part001+Arcade150.YB_1.0.0.0_x64.msix.part002+Arcade150.YB_1.0.0.0_x64.msix.part003+Arcade150.YB_1.0.0.0_x64.msix.part004 Arcade150.YB_1.0.0.0_x64.msix
```

合并后的文件 SHA-256：

`AD108FE8E56F264CFDAF9FDDAB9018068678339A20DBA99CB64560A8BEE4219A`

校验示例：

```cmd
certutil -hashfile Arcade150-1.0.0-win-x64-unactivated.zip SHA256
certutil -hashfile Arcade150.YB_1.0.0.0_x64.msix SHA256
```

各分卷的独立校验值见 Release 中的 `SHA256SUMS.txt`。

## 使用未激活便携版

1. 解压合并后的 ZIP 到任意文件夹。
2. 将发行方提供的签名 `license.dat` 放到 `Arcade150.exe` 同目录。
3. 双击 `Arcade150.exe` 启动。
4. 没有 `license.dat`、授权无效或次数用完时，程序会提示并拒绝启动。

- 本版本不包含 `license.dat`，也不提供授权生成工具。
- 请勿把签发给你的 `license.dat` 公开发布；它属于你的授权凭证。
- 关闭主程序后，再次打开会再次检查授权与剩余次数。

## 安装 MSIX 版

1. 合并 4 个分卷，并按上面的 SHA-256 校验。
2. 导入随 Release 提供的公共证书 `Arcade150.YB.CodeSigning.cer`。需要管理员权限。可以双击证书走安装向导，或在管理员 PowerShell 中运行：

```powershell
Import-Certificate -FilePath .\Arcade150.YB.CodeSigning.cer -CertStoreLocation Cert:\LocalMachine\TrustedPeople
Import-Certificate -FilePath .\Arcade150.YB.CodeSigning.cer -CertStoreLocation Cert:\LocalMachine\Root
```

3. 双击合并后的 `Arcade150.YB_1.0.0.0_x64.msix`，或在 PowerShell 中运行：

```powershell
Add-AppxPackage -Path .\Arcade150.YB_1.0.0.0_x64.msix
```

4. 从开始菜单打开 **Arcade150**。

- 该版本由 **CN=YB** 自签名；证书指纹（SHA-1）：`9D0436576CD2B011D07F8E9923C7596E87453B6F`。不先信任该证书时，Windows 会提示“无法验证此应用包的发布者证书”。
- v1.0.0 的 MSIX 已内置 `license.dat`（许可证名称 `Arcade150 Appx`，永久有效，开启次数不限）。
- 如果系统仍提示发布者未知，请关闭安装窗口，确认上面的两条证书导入成功后再打开安装包。

## 授权与开启次数

- `license.dat` 是签名文件，可包含许可证名称、开启次数和到期时间。`useLimit = 0` 或缺少该字段表示**不限次数**。
- 有限次数时的计数规则：

| 操作 | 计入开启次数 |
| --- | --- |
| 启动一次主程序 `Arcade150.exe` | 计 1 次（一次主程序会话只计一次） |
| 在该主程序界面中启动游戏 exe 或 `--host` 子进程 | 不重复计数 |
| 直接双击受保护的独立游戏 exe | 计 1 次 |
| 没有有效主会话的 `--host` 启动 | 计 1 次 |
| 仅校验 License（`--license-check`）或使用正版器查验 | 不计次数 |

- 次数用完后，再次主程序启动或直接启动独立游戏都会被拒绝并显示提示；需要向发行方取得新 License。
- 已用次数保存在当前 Windows 用户的 `%LOCALAPPDATA%\Arcade150\usage` 下，并与 LicenseId 绑定。它是本地离线计数，不联网同步；重装系统、切换 Windows 用户或更换设备后按新环境重新计数。
- 没有“只展示、不扣减”的模式；当前 MSIX 内置的是 `useLimit = 0` 的不限次数许可证。若需要有限次数，请使用未激活便携版并放置相应 `license.dat`。

## 系统要求

- Windows 11 x64（本项目在此环境构建和验证）。
- 主程序为自包含发布，无需另外安装 .NET。
- 联机游戏需要设备处于同一局域网；首次联机如被防火墙拦截，请允许专用网络访问。
- MSIX 安装需要先信任 CN=YB 证书，通常需要一次本机管理员操作。便携版不需要安装。

## 常见问题

**安装 MSIX 时显示“Publisher: Unknown”或“无法验证此应用包的发布者证书”**

请按“安装 MSIX 版”导入 `Arcade150.YB.CodeSigning.cer` 到 `LocalMachine\TrustedPeople` 和 `LocalMachine\Root`，然后关闭并重新打开安装包。也可以运行 `certutil -dump Arcade150.YB.CodeSigning.cer` 确认指纹为 `9D0436576CD2B011D07F8E9923C7596E87453B6F`。

**提示“授权校验失败”**

便携版请确认 `license.dat` 与 `Arcade150.exe` 在同一目录，文件未被修改，并且属于有效的 Arcade150 许可证。MSIX 版已内置许可证，无需另行放置。

**提示“使用次数已用完”**

你的本机已扣完该 License 的开启次数。请联系发行方取得新 License；`useLimit = 0` 的 License 不会受此限制。

**联机游戏看不见房间**

确认双方在同一局域网/同一网段，允许 Arcade150 与相关游戏 exe 通过 Windows 专用网络防火墙，并确认输入的主机地址或发现方式正确。联机使用本地 UDP 发现和 TCP 通信，不需要外网。

**如何更新？**

下载新版 Release 的新安装包/便携 ZIP 进行更新；本项目不提供自动更新器，也不会在后台联网更新。

**正版器在哪里？**

正版器及私钥材料只由发行方内部持有，不随本仓库或 Release 发布。

## 发布验证

- MSIX 身份：`Arcade150.YB`，版本 `1.0.0.0`，x64，CN=YB 代码签名。
- 经 Microsoft MSIX Packaging Tool 1.2024.405.0 转换，并完成 hydration、签名与校验。
- 1 个 Application（`Arcade150.exe`，`Windows.FullTrustApplication`）、58 个 Assets。
- 内容：87 个联机游戏文件夹、3 个 Unity 基础游戏、60 个 C++ DLL；11,223 个受保护文件与最终 MSIX 逐一做 SHA-256 对比一致。
- `SHA256SUMS.txt` 与 `release-manifest.json` 列出了 Release 附件的校验值。

---

© Arcade150. 第三方商标与素材归各自权利人所有。
