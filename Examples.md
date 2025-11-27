# 📘 Examples

## 🛒 Cart Example

```bash
<AppText>{t('cart.items', {count: 1})}</AppText>
```

## 🌍 Locale Switcher

```bash
const { setLocale } = useLang();

<Button title="हिंदी" onPress={() => setLocale("hi")} />
```

## 🧾 E-commerce Price Formatting

```bash
<AppText>{t('product.price', {amount: 1299.99})}</AppText>
```

## 📝 Animated Header

```bash
<AppText variant="titleLarge" animation="fade">
  Welcome Back!
</AppText>
```
