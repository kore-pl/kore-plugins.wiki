# kore-plugins · 安装

内容忠实摘自仓库 [README.md](https://github.com/kore-pl/kore-plugins#readme)。

## 发现渠道，不是信任源

索引**只回答"有哪些插件、在哪个版本、包多大、摘要是什么"**，它不证明包可信。安装时由 kore **自算包 sha256** 并与索引声明比对，不符即拒、不落盘。索引被篡改也过不了安装这一关——信任根在 kore 二进制内置的公钥与本地计算结果，不在这个仓。

## 无审核 / 无账号 / 离线可用

- **无审核**：任何人可提 PR 增改条目，合并即发布；使用者自行决定是否安装。
- **无账号**：不收集身份、不要求登录、不隐藏上报（G-10）。
- **离线可用**：`kore` 读本地索引缓存（`paths.index_dir`，默认 `/var/lib/kore/index`），零后台出站；商店只做索引读取 / 验签 / 安装触发，`POST /store/install` 支持本地包（`package_path`）或按索引下载（`download=true`，URL 与 `sha256` 只取自已验签索引、请求体不能注入地址，防 SSRF）。

## 静态市场页（`market/`）

`market/index.html` 是一个**断网可开、零框架、纯静态**的插件市场页（M5-B）：双击文件即可在 `file://` 下打开，不发起任何网络请求、不依赖服务端。

- **数据来源**：`market/plugins.js` 由 `bash scripts/build-market.sh` 从 `index/plugins.json` 构建期内嵌生成（`window.KORE_PLUGINS = [...]`）。页面引用本地脚本，**不用 fetch**——`file://` 下 fetch 会被浏览器拦截，内嵌数据天然规避该问题。索引变更后重跑构建即可刷新页面。
- **只内嵌显示字段**：`id / name / version / depth_level / description / scenario_tags` 六项；`download_url` 等外链不进生成物，页面无 CDN、无 http(s) 外链。
- **摘要来源**：索引 schema 无 `description` 字段，构建脚本在缺失时以「名称（场景：tags）」生成中性摘要，不编造插件能力；若后续条目自带 `description` 则优先采用。
- **页面功能**：原生 JS 搜索框（按 id / 名称 / 场景标签过滤），`production` / `basic` 深度等级标识，页面内断网与无账号无审核提示。
- **首屏预算**：独立页面，不进 kore 首屏预算；零框架、零 npm/node 运行时依赖，生成脚本仅用 python3 标准库。

```bash
bash scripts/build-market.sh   # 生成 market/plugins.js（断网可开，构建期数据内嵌）
```

## 索引格式

`index/plugins.json` 顶层 `schema_version=1`，`plugins[]` 每条必填 12 个字段：
`id / name / version / depth_level / lifecycle / size_bytes / sha256 / download_url / requires_kore / depends_on / conflicts / scenario_tags`。

**条目数与各插件版本以 `index/plugins.json` 为准**（版本账本见 `index/versions.lock.json`），本文不重复枚举，避免写死易过期数字；`depth_level` / `lifecycle` 来自各插件仓的 `info.json`，产品插件评级口径以 kore 的 `docs/PLUGIN-MATURITY.md` 为准（echo 为验证件）。

**非 schema 字段 `capabilities`**：按当前索引快照，3 条历史条目（`terminal 0.2.0`、`process 0.2.1`、`discover 0.3.0`）多带 `capabilities` 数组。它**不是** kore `market.Plugin` 的 12 字段 schema 之一，解析端 lenient 忽略（不参与校验、不参与安装判定）。**不得为此改 `index/plugins.json`**——索引内容与 `plugins.json.sig` 绑定，改内容必须重新签名（私钥不在本机），留待下次重签时统一清理。

**`size_bytes` 口径**：该值是各插件仓 `info.json` 里的**自指估算值**（`info.json` 在 tarball 内，改这个数字会改包体本身），与 release 资产实测 size 的偏差可达 ±32 字节且非单调——精确相等通常存在但不保证（`container 0.5.1` 用精确搜索取到不动点 `1527626`；`ssh-guard 0.3.0` 实测 2840608 / 声明 2840609 属正常）。**索引入库与下载校验以 release 资产实测 size 为准，声明值仅作预检参考**；详见 `scripts/validate-index.sh` 顶部注释。



## 章节导航

- [发现渠道，不是信任源](Installation#发现渠道-不是信任源)
- [无审核 / 无账号 / 离线可用](Installation#无审核-无账号-离线可用)
- [静态市场页（`market/`）](Installation#静态市场页-market)
- [索引格式](Installation#索引格式)
- [场景预设（`presets/`）](Usage#场景预设-presets)
- [校验](Usage#校验)
- [签名链与轮换（引用提案 0002 §2 M2-B / R2）](Configuration#签名链与轮换-引用提案-0002-2-m2-b-r2)
- [开源与贡献](FAQ#开源与贡献)


## 相关页面

[首页](Home) · [安装](Installation) · [配置](Configuration) · [使用](Usage) · [常见问题](FAQ) · [变更记录](Changelog)
