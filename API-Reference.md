# 📘 API Reference

```<AppText>``` Props

| Prop         | Type                       | Default             | Description                    |
| ------------ | -------------------------- | ------------------- | ------------------------------ |
| `variant`    | `TypographyVariant`        | `'body1'`           | Predefined text style          |
| `color`      | `string \| keyof colors`   | `theme.colors.text` | Text color from theme or hex   |
| `size`       | `number \| 'auto'`         | `variant based`     | Font size (responsive if auto) |
| `weight`     | `FontWeight`               | `variant based`     | Font weight (100-900)          |
| `align`      | `TextAlign`                | `auto`              | Text alignment                 |
| `responsive` | `boolean`                  | `true`              | Enable responsive scaling      |
| `script`     | `ScriptCode`               | `auto`              | Force specific script          |
| `direction`  | `'auto' \| 'ltr' \| 'rtl'` | `'auto'`            | Text direction                 |
| `animation`  | `AnimationConfig`          | `undefined`         | Animation configuration        |
| `truncate`   | `boolean \| number`        | `false`             | Truncate with expand option    |
| `shadow`     | `boolean`                  | `false`             | Text shadow                    |
| `italic`     | `boolean`                  | `false`             | Italic style                   |
| `selectable` | `boolean`                  | `false`             | Text selection on web          |

```<AppTextProvider>``` provider

```
<AppTextProvider theme={customTheme}>
  <App />
</AppTextProvider>
```

```<LocaleProvider>``` multilang provider

| Name           | Type   |
| -------------- | ------ |
| locale         | string |
| fallbackLocale | string |
| translations   | object |
| onLocaleChange | fn     |

## Hooks

### useLang() 
```const { locale, setLocale } = useLang();``` 
### useAppText()
```const { translate } = useAppText();```
