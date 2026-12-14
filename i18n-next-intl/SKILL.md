---
name: i18n-next-intl
description: 做需求时把用户可见文案翻译成中文和英文，写入 next-intl 的 messages/en 与 messages/zh-cn。外链和格式用 rich 标签并在组件里接上 t.rich，最后按 name、zh-cn、en 列出本次文案。Use when a task adds or changes user-facing copy and needs i18n, internationalization, 国际化, or 文案.
---

# 需求文案国际化

这次任务里新增或改动的用户可见文案走这里。日志、注释、代码标识符保持原样。

## 1. 定位 message 文件

完成标准：确定 namespace，且 `messages/en` 与 `messages/zh-cn` 都存在。

- 文案在 `messages/{locale}/{namespace}.json`。文件名就是 namespace，例如 `messages/zh-cn/stores.json`
- 组件已有 `useTranslations('stores')` 时，沿用该 namespace
- 还没有时，按页面功能对应已有 json（商店页面对 `stores.json`）
- 对不上，或有多个候选：先问用户，再写文件
- 需要新建 namespace 时，先确认名称，再在 `en` 和 `zh-cn` 各建一份同名 json
- 找不到这两个 locale 目录：停下，问 message 目录在哪

写入范围只有 `en` 和 `zh-cn`。其他 locale 保持原文件，并在结果里说明未改。

## 2. 写入两侧文案

完成标准：同一个 key 在 `en` 和 `zh-cn` 都有值；嵌套、驼峰和缩进与该文件已有 key 一致。

- 汇报路径是 namespace 加点号：`stores.connectEtsyShop`。嵌套则是 `projects.publish.selectStore.title`
- 中文和英文都写成自然文案，两侧一起落文件
- 变量沿用该文件的花括号，例如 `{name}`、`{count}`
- 新 key 放在相邻 key 旁边，保留文件原有的键顺序

## 3. 外链和格式

完成标准：带链接或格式的句子在 JSON 里使用 rich 标签，组件用 `t.rich` 把标签映射出去；纯文本用 `t('key')`。两侧的标签和变量一一对应。链接地址放在组件里，不写进 JSON。

```json
"connectAgreement": "连接即表示你同意我们的<terms>服务条款</terms>和<privacy>隐私政策</privacy>。"
```

```json
"connectAgreement": "By connecting, you agree to our <terms>Terms of Service</terms> and <privacy>Privacy Policy</privacy>."
```

```tsx
t.rich('connectAgreement', {
  terms: (chunks) => <Link href={termsUrl}>{chunks}</Link>,
  privacy: (chunks) => <Link href={privacyUrl}>{chunks}</Link>,
})
```

- 加粗等同理：`<bold>{name}</bold>`，映射到带样式的元素
- 站内链接用项目已有的 locale `Link`；外链用 `<a href={url} target="_blank" rel="noopener noreferrer">`
- 标签名表达含义，例如 `terms`、`privacy`、`bold`
- 链接地址还不清楚时，先问用户，再写组件映射
- 组件里的用户可见硬编码换成 `t()` 或 `t.rich()`

## 4. 列出本次文案

完成标准：本次新增或修改的每一条都在表里，且与两个 message 文件一致。列名固定为 `name`、`zh-cn`、`en`。

```
name  zh-cn  en
stores.connectEtsyShop  连接你的 Etsy 商店  Connect Your Etsy Shop
```
