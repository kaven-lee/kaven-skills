---
name: i18n-next-intl
description: While implementing a task, translate user-facing copy into Chinese and English and write it to the next-intl messages/en and messages/zh-cn files. Render links and formatting with rich tags and t.rich, then list this task's copy by name, zh-cn, and en. Use when a task adds or changes user-facing copy and needs i18n, internationalization, 国际化, or 文案.
---

# Internationalize task copy

User-facing copy added or changed in this task goes through here. Leave logs, comments, and code identifiers as they are.

## 1. Locate the message files

Done when the namespace is chosen and both `messages/en` and `messages/zh-cn` exist.

- Copy lives in `messages/{locale}/{namespace}.json`. The filename is the namespace, for example `messages/zh-cn/stores.json`
- When the component already calls `useTranslations('stores')`, keep that namespace
- Otherwise match the page's feature to an existing json file (a stores page maps to `stores.json`)
- When nothing matches, or more than one file could, ask the user before writing
- When a new namespace is required, confirm the name first, then create the same json file under both `en` and `zh-cn`
- When those two locale directories are missing, stop and ask where the message directory is

Write only `en` and `zh-cn`. Leave every other locale file unchanged, and say so in the result.

## 2. Write both locales

Done when the same key has a value in both `en` and `zh-cn`, and nesting, camelCase, and indentation match the keys already in that file.

- Report each path as namespace plus dotted keys: `stores.connectEtsyShop`. Nested keys look like `projects.publish.selectStore.title`
- Write natural Chinese and natural English, and land both in the files together
- Keep the file's existing brace placeholders, such as `{name}` and `{count}`
- Place a new key beside related keys, and keep the file's existing key order

## 3. Links and formatting

Done when a sentence with a link or formatting uses rich tags in JSON, and the component maps those tags with `t.rich`. Plain text uses `t('key')`. Tags and placeholders match on both sides. URLs stay in the component, not in JSON.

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

- Bold works the same way: `<bold>{name}</bold>`, mapped to a styled element
- In-app links use the project's locale-aware `Link`. External links use `<a href={url} target="_blank" rel="noopener noreferrer">`
- Name each tag for what it is, such as `terms`, `privacy`, or `bold`
- When the URL is not known yet, ask the user before wiring the component
- Replace hardcoded user-facing copy in the component with `t()` or `t.rich()`

## 4. List this task's copy

Done when every string added or edited in this task appears in the table and matches the two message files. The columns are exactly `name`, `zh-cn`, and `en`.

```
name  zh-cn  en
stores.connectEtsyShop  连接你的 Etsy 商店  Connect Your Etsy Shop
```
