# loon-intl-rule

Loon rule subscriptions exported from a local Loon profile (`default.lcf`).

## 1. 国际规则 (Speedtest International) — 18500 rules

`https://raw.githubusercontent.com/cats798/loon-intl-rule/main/speedtest-international.lsr`

- 18488 `DOMAIN`, 3 `DOMAIN-SUFFIX`, 9 `IP-CIDR` (no-resolve), 2 `DOMAIN-KEYWORD`
- Originally exported from subscription tag `国际规则` (`SpeedtestInternational.lsr`): 各国运营商 speedtest 域名。

## 2. 漏出兜底的 14 个域名 (drop-through)

`https://raw.githubusercontent.com/cats798/loon-intl-rule/main/drop-through.lsr`

Hosts observed to fall to `FINAL,emby` (no rule matched) — `loon_rule_match` trace:

```
google.com  youtube.com  github.com  netflix.com  spotify.com  instagram.com
x.com  t.co  whatsapp.com  amazon.com  microsoft.com  live.com
cloudflare.com  facebook.com
```

## 格式

Two-segment Loon rule lines (`TYPE,key`), no policy in the file —
Loon assigns the policy from the subscription line / import prompt.

```
# 在 Loon 里添加远程规则时指定 policy，例如：
https://raw.githubusercontent.com/cats798/loon-intl-rule/main/drop-through.lsr, policy=全球手动策略, tag=drop-through, enabled=true
```
