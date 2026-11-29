# ruleset.skk.moe (Mirror & sing-box SRS)

本仓库自动同步官方上游 [SukkaLab/ruleset.skk.moe](https://github.com/SukkaLab/ruleset.skk.moe)（规则源码位于 [SukkaW/Surge](https://github.com/SukkaW/Surge)），并自动将 `sing-box/` 下的 `.json` 规则集编译为二进制 `.srs` 文件。

> **重要提示**：由于 GitHub Fork 关系元数据指向第三方仓库，**请勿在 GitHub 网页点击 “Sync fork”**。仓库已配置每日自动同步（北京时间 04:00），也可在 Actions 页面手动运行 **Sync Upstream & Compile SRS**。

## 目录说明与订阅地址

基础前缀：`https://raw.githubusercontent.com/Siu-Leung/ruleset.skk.moe/master/`

| 客户端 | 目录 | 格式 | 说明 |
| :--- | :--- | :--- | :--- |
| **Clash / Mihomo** | `Clash/` | `.txt` | `domainset/` (`domain`)、`non_ip/` (`classical`)、`ip/` (`ipcidr`) |
| **Surge / Shadowrocket / Loon** | `List/` | `.conf` | `DOMAIN-SET` 对应 `domainset/`，`RULE-SET` 对应 `non_ip/`、`ip/` |
| **sing-box (1.10+)** | `sing-box/` | `.json` / `.srs` | 推荐使用预编译的 `.srs` 二进制规则集（体积更小、加载更快） |
| **Surfboard** | `Surfboard/` | `.conf` | `non_ip/` 与 `ip/` |
| **Surge 模块** | `Modules/` | `.sgmodule` | 按需启用 |

### 示例（Mihomo）

```yaml
rule-providers:
  sukka_reject_domainset:
    type: http
    behavior: domain
    format: text
    url: "https://raw.githubusercontent.com/Siu-Leung/ruleset.skk.moe/master/Clash/domainset/reject.txt"
    path: ./ruleset/sukka_reject_domainset.txt
    interval: 86400
```

### 示例（sing-box）

```json
{
  "tag": "sukka-reject-domainset",
  "type": "remote",
  "format": "binary",
  "url": "https://raw.githubusercontent.com/Siu-Leung/ruleset.skk.moe/master/sing-box/domainset/reject.srs"
}
```

## 安全与使用注意

* `Modules/sukka_mitm_all_hostnames.sgmodule` 会对几乎全部 443 流量开启 MitM，仅在明确需要时谨慎启用。
* 部分 Surge 模块（如 `Modules/sukka_enhance_adblock.sgmodule`）内部引用 `https://ruleset.skk.moe/Mock/...` 以保证正确的 JS MIME 类型。
* 已移除上游的 `CNAME` 文件，如需为本仓库启用 GitHub Pages 不会再与 `ruleset-mirror.skk.moe` 冲突。
* 本仓库遵循上游的 [AGPL-3.0](LICENSE) 协议。
