# loon-intl-rule

Loon rule subscription: **SpeedtestInternational / 国际规则**

Exported from a local Loon profile (`default.lcf`), subscription tag `国际规则`,
source `SpeedtestInternational.lsr`.

- 18500 rules, all policy `全球手动策略` in the original profile — replace the policy
  with whatever group you want when importing:
  `loon: https://raw.githubusercontent.com/cats798/loon-intl-rule/main/speedtest-international.lsr, policy=全球手动策略`
- 18488 `DOMAIN`, 3 `DOMAIN-SUFFIX`, 9 `IP-CIDR` (no-resolve), 2 `DOMAIN-KEYWORD`
  (the two hostnames with underscores are not valid DOMAIN keys in Loon).

Loon 导入方式：复制下面的链接，在 Loon → 配置 → 规则 → 远程规则 中添加：

```
https://raw.githubusercontent.com/cats798/loon-intl-rule/main/speedtest-international.lsr
```
