# Languages

**English is LandWard's default language.** With `language.use-client-locale: true`,
players receive the bundled language matching their Minecraft client. Unsupported
clients use `language.default` from 1.0.4.0; invalid default codes use English.
Console messages use `language.console`. No language selection command is needed.

```yaml
language:
  default: en_US
  console: en_US
  use-client-locale: true
```

Use full codes, with no extra spaces. YAML accepts both `fi_FI` and `"fi_FI"`;
the shipped examples use unquoted language codes. Set `default: fi_FI` for Finnish.
Reload with `/claimadmin reload`. Newly bundled files are copied automatically to
`plugins/LandWard/lang/`; missing keys are added without replacing customized text.
Missing message keys fall back to English. The legacy `language.fallback` entry
does not select a different catalog.

## Released languages (1.0.3.0)

| Language | Code |
|---|---|
| English | en_US |
| Dutch | nl_NL |
| German | de_DE |
| French | fr_FR |
| Spanish | es_ES |
| Brazilian Portuguese | pt_BR |
| Italian | it_IT |
| Polish | pl_PL |
| Turkish | tr_TR |
| Russian | ru_RU |
| Simplified Chinese | zh_CN |
| Japanese | ja_JP |
| Korean | ko_KR |

## Additional languages (since 1.0.4.0)

These 19 complete catalogs bring LandWard 1.0.4.0 to 32 languages. The new
translations are initial machine-assisted
translations with technical validation; native-speaker wording improvements are welcome.

| Language | Code |
|---|---|
| Finnish | fi_FI |
| Danish | da_DK |
| Swedish | sv_SE |
| Norwegian Bokmål | nb_NO |
| Norwegian Nynorsk | nn_NO |
| Icelandic | is_IS |
| Faroese | fo_FO |
| Indonesian | id_ID |
| Vietnamese | vi_VN |
| Czech | cs_CZ |
| Romanian | ro_RO |
| Ukrainian | uk_UA |
| Hungarian | hu_HU |
| Thai | th_TH |
| Filipino | fil_PH |
| Malay | ms_MY |
| Hindi | hi_IN |
| Arabic | ar_SA |
| Traditional Chinese | zh_TW |

Bokmål's Java client code `no_no` maps to `nb_NO.yml`; both `no_NO` and `nb_NO`
work in configuration. Nynorsk stays separate. Filipino uses `fil_ph`.
Hyphens and locale-code capitalization are normalized. Traditional Chinese
uses `zh_tw`; Simplified Chinese remains a separate translation.

Arabic text is stored in normal logical Unicode order. The client controls
font rendering and bidirectional display; commands, paths and placeholders
retain their executable spelling. Server-console rendering depends on the
terminal. Check Arabic menus visually with your client/font combination.

When customizing messages, retain `{placeholders}`, commands and permission
identifiers exactly. The bundled files include menus, hover text, environmental
protection, warps, placeholders, startup and update messages.
