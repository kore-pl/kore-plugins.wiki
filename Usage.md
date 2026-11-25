# kore-plugins · 使用

内容忠实摘自仓库 [README.md](https://github.com/kore-pl/kore-plugins#readme)。

## 场景预设（`presets/`）

8 类预设均为 `schema_version=1` 的 JSON，含 `id / name / description / out_of_box / plugins[]`，每项插件引用 `{id, version, desired}`（`desired` ∈ `enabled|disabled`）。**只引用索引中真实存在的插件 id，且 `version` 必须与 `index/plugins.json` 一致**（`validate-presets.sh` 强校验，不一致即 FAIL）；各预设的具体组成以 `presets/*.json` 为准，下表只说明用途与口径。

| 预设 | 用途与组成（以 `presets/*.json` 为准） |
| --- | --- |
| `minimal` | 不启用任何插件，仅主壳运行；资源基线与故障隔离的干净起点。开箱可用。 |
| `dev` | echo 验证件 + `runtime-node` / `runtime-python` 联调；全部 basic，非开箱可用。 |
| `web-lite` | `site` + `ssl` + `runtime-php`，最小动态 Web；生产级，开箱可用。 |
| `web-pro` | `site` + `ssl` + `monitor` + `logs` + `runtime-php` + `db-mysql` 的 PHP + MySQL 生产栈；生产级，开箱可用。 |
| `db-only` | `db-mysql` + `file` + `backup` + `redis`；`db-postgres` 与 `db-mysql` 在索引中声明互斥，仅引用并默认 `disabled`。生产级，开箱可用。 |
| `gateway` | `site` + `ssl` + `dns` + `firewall` 承担网关/反向代理；含 basic（`dns`），非开箱可用。 |
| `security` | `ssh-guard` + `integrity` + `ssl` + `firewall` + `waf` 安全加固；含 basic，非开箱可用。 |
| `full` | 覆盖索引中绝大多数插件（`terminal` / `process` / `discover` 暂未纳入）：`site` / `monitor` / `echo` 默认启用，其余引用但默认 `disabled`；含 basic，非开箱可用。 |

`out_of_box` 标记"开箱可用"：按 G-20，预设标 `out_of_box=true` 时**不得启用** `depth_level=basic` 的插件（`validate-presets.sh` FAIL 级拦截）；basic 插件可以被引用，但必须默认 `disabled`。

## 校验

```bash
bash scripts/validate-index.sh     # 索引：schema / id 唯一 / sha256 格式 / 版本账本 / 验签 / 预设引用
KORE_INDEX_SKIP_SIG=1 bash scripts/validate-index.sh   # 仅 PR CI：跳过 ed25519 验签，其余照常
bash scripts/validate-presets.sh   # 预设：id 引用 / 常驻≤3 / 合计 RSS / sha256 / basic 不开箱
make presets-check                  # 等价入口（G-18）
make check                          # 聚合：索引校验 + 预设校验（默认全量验签）
KORE_INDEX_SKIP_SIG=1 make check    # 聚合但跳过验签（只给 PR schema 校验用）
```

`KORE_INDEX_SKIP_SIG=1` 是**唯一**的签名开关，只跳过 ed25519 验签；schema / 字段 / 账本 / 预设引用照常全量校验，`index/plugins.json.sig` 缺失仍 FAIL。**默认行为不变、fail-closed**：不设或 `=0` 全量验签，非法取值直接 FAIL，启动会打印一行当前模式。

预设合计 RSS：48 MiB 为硬红线（超则 FAIL），24 MiB 与 19.2 MiB 仅记 WARN 不判失败（G-03 / G-18，裁决按 resident 实测中位数求和；本仓用索引 `size_bytes` 作体积代理，可用 `KORE_PRESETS_MEASURED_JSON` 注入实测值覆盖）。反向验证：临时副本注入未知插件 id 或第 4 个常驻插件，脚本必须以 `[FAIL]` 退出（非 0）；把 `plugins.json` 里任一 `sha256` 改一个字符，`make check` 必须以 `[FAIL]` 退出。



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
