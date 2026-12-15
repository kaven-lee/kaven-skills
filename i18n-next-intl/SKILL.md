---
name: i18n-next-intl
description: When adding or changing UI copy in a next-intl project, update the en and zh-cn messages, the component calls, and rich-text links together, then output this task's Chinese and English copy table.
disable-model-invocation: true
---

# Sync this task's Chinese and English copy

Handle only user-visible text added or changed in this task, including placeholders, error messages, and accessibility labels. Leave logs, comments, code identifiers, and unrelated copy as they are.

## 1. Locate the messages

- Check `messages/en` and `messages/zh-cn`. If either directory is missing, ask for the actual path first. Change messages for these two languages only.
- Keep the translation function and namespace already used at the call site. Locate the file as `messages/{locale}/{namespace}.json`. For example, `t('title')` inside `useTranslations('stores.connect')` maps to `connect.title` inside `stores.json`, and the full path is `stores.connect.title`.
- When there is no existing call, look up the single file that matches the feature. If none matches, or more than one could, ask the user to choose first. Before creating a namespace, confirm the name, then add the matching file for both languages and keep existing content.

## 2. Sync messages and calls

- Reuse a key only when both the meaning and the usage context match. Before changing an existing key, check the other call sites. If only the current context needs new copy, create a separate key so other pages stay unchanged.
- Write natural Chinese and natural English at the same time. Place a new key beside related keys. Follow the existing nesting, camelCase names, and indentation, and keep the order of the other keys.
- Plain text uses `t('key')`. Dynamic values use named parameters such as `{name}` and are passed at the call site. Keep existing ICU parameters and plural meaning. Different languages may adjust word order and plural branches.
- When the sentence contains a link or styling, write the whole sentence into the message and map paired semantic tags with `t.rich`. Leave the URL in the component. If the target is unclear, ask first. In-app links use the project's localized `Link`. External links follow the example below.

For example, write the following message into both `stores.json` files.

**zh-cn**

```json
{"agreement": "连接即表示你同意我们的<terms>服务条款</terms>。"}
```

**en**

```json
{"agreement": "By connecting, you agree to our <terms>Terms of Service</terms>."}
```

The component uses the `stores` namespace.

```tsx
t.rich('agreement', {
  terms: (chunks) => (
    <a href={termsUrl} target="_blank" rel="noopener noreferrer">{chunks}</a>
  ),
})
```

## 3. Verify and deliver

Parse the changed JSON. Check one by one that every full key path touched this time has a value in both languages, and that parameter names and rich-text tags match the call site. Run the project's existing relevant checks, and say what was not verified.

Read each key added or changed in this task from the final files, one key per row, keeping parameters and tags verbatim. Use only the three columns below, and state that the other languages were not changed.

| name | zh-cn | en |
| --- | --- | --- |
| `stores.agreement` | `连接即表示你同意我们的<terms>服务条款</terms>。` | `By connecting, you agree to our <terms>Terms of Service</terms>.` |
