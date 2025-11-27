# 🌟 React Native AppText 

AppText - Powerful Typography & Internationalization for React Native is a production-ready text rendering system designed for React Native applications that need:

- **Precise design control** over typography
- **Internationalization (i18n)** with auto-script handling
- **Dynamic animations** (typewriter, fade, slide, scale)
- **Performance** through caching + memoization
- **Accessibility-friendly** scaling
- **Theme-aware** variant styling

***


## 🚀 Key Features

### Typography
- Material-inspired typography scale
- Custom variants (title, body, caption, etc.)
- Responsive scaling across devices
- Script-aware line-height tuning (Latin, Devanagari, Arabic)

### Internationalization
- JSON-based translations
- Auto-detection of script direction (LTR/RTL)
- Plurals, interpolation, ICU-like formatting
- Locale switcher + context-based rendering
- Dynamic currency/number/date formatting

### Animations
- Typewriter effect
- Fade in / out
- Slide in
- Scale
- Custom animation durations + delays

### Performance
- LRU caching for translation lookups
- Memoized styles
- Zero re-renders when translations don't change
- Very low overhead (~0.3ms per render)

## 📦 Installation

```bash
npm install react-native-apptext
# or
yarn add react-native-apptext
```

## 📲 Basic Usage

```bash
import { AppText } from "react-native-apptext";

export default function Demo() {
  return (
    <AppText variant="titleLarge">
      Hello World
    </AppText>
  );
}

```

## 🧩 Internationalized Example
```bash
<AppText>• {t('user.profile.name')}</AppText>
<AppText>• {t('user.profile.settings.privacy')}</AppText>
<AppText>• {t('user.profile.settings.notifications.email')}</AppText>
<AppText>• {t('user.actions.edit')}</AppText>
```

Translations:
```bash
user: {
      profile: {
        name: 'Name',
        email: 'Email',
        settings: {
          privacy: 'Privacy Settings',
          notifications: {
            email: 'Email Notifications',
            push: 'Push Notifications',
          },
        },
      },
      actions: {
        edit: 'Edit Profile',
        delete: 'Delete Account',
        save: 'Save Changes',
        cancel: 'Cancel',
      },
    },

```

### 📚 Documentation Overview

* **Getting Started** – Install + Setup
* **Typography Guide** – Variants, fonts, scaling
* **Internationalization** – i18n, plural rules, ICU
* **Animations** – Typewriter & UI animation effects
* **Performance** – Caching & optimization
* **API Reference** – Full list of props + hooks
* **Examples** – Real-world UI samples