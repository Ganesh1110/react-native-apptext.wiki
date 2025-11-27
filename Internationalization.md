# Internationalization (i18n)

AppText includes a lightweight but powerful i18n engine.

## 🧩 Basic Translation
```bash
<AppText>{t('auth.login')}</AppText>
```

Translation:
```bash
{
  "auth": {
    "login": "Login"
  }
}

```

## 🔢 Interpolation
```bash
{
  "cart": {
    "items": "You have {{count}} items"
  }
}
```
```bash
<AppText>{t('cart.items', {count: 1})}</AppText>
```
Result:
```bash
You have 3 items
```

## 📦 Pluralization
```bash
{
  "cart": {
    "items_one": "1 item",
    "items_other": "{{count}} items"
  }
}
```

## 🇺🇳 Auto Script Detection

AppText updates layout direction automatically.

## 💱 Number & Currency Formatting
```bash
<AppText>{t('price', {amount: 1299.99})}</AppText>
```

## 🌐 Locale Switching
changeLanguage(lang) - Switch to a different language
```bash
import AppText, {useLang} from 'react-native-apptext';
const { changeLanguage } = useLang();

<Button
title="🇺🇸 English"
onPress={() => changeLanguage('en')}
color={language === 'en' ? '#007AFF' : '#666'}
/>
```
App updates instantly.