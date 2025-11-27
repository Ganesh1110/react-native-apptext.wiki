# 🚀 Getting Started

This guide covers the installation, setup, and minimal configuration needed to start using AppText.

## 🔧 Installation

```bash
npm install react-native-apptext
# or
yarn add react-native-apptext
```

## 📝 Using Direct Strings
```bash
<AppText>Simple text without translation</AppText>
```

## 🏗 Setup AppTextProvider

Wrap your app with:
```bash
import React from "react";
import { View } from "react-native";
import AppText, { AppTextProvider } from "react-native-apptext";

export default function App() {
  return (
    <AppTextProvider>
      <View style={{ padding: 20 }}>
        <AppText.H1>Welcome to AppText</AppText.H1>

        <AppText.Body color="secondary">
          Beautiful, performant text with i18n built-in
        </AppText.Body>

        <AppText variant="caption" style={{ marginTop: 8 }}>
          60FPS • LRU Cache • Lazy Loading • 50+ Scripts
        </AppText>
      </View>
    </AppTextProvider>
  );
}
```

## 🌍 Add LocaleProvider for i18n

Wrap your app with:
```bash
import React from "react";
import { View, TouchableOpacity, StyleSheet } from "react-native";
import AppText, { LocaleProvider, useLang } from "react-native-apptext";

// 1. Define translations (English and Arabic only)
const translations = {
  en: {
    welcome: "Welcome",
    greeting: "Hello, {{name}}!",
  },
  ar: {
    welcome: "مرحباً",
    greeting: "مرحباً، {{name}}!",
  },
};

// 2. Wrap with LocaleProvider
export default function App() {
  return (
    <LocaleProvider
      translations={translations}
      defaultLanguage="en"
      fallbackLanguage="en"
      useICU={true}
    >
      <MyApp />
    </LocaleProvider>
  );
}

// 3. Use translations
function MyApp() {
  const { t, changeLanguage, language } = useLang();

  // The name to be interpolated
  const userName = "Alice";

  return (
    <View style={styles.container}>
      <AppText.H2 style={styles.heading}>
        {/* Example 1: Simple translation */}
        {t("welcome")}
      </AppText.H2>

      <AppText style={styles.text}>
        {/* Example 2: Interpolation */}
        {t("greeting", { name: userName })}
      </AppText>

      {/* Language switcher */}
      <View style={styles.languageSwitcher}>
        {["en", "ar"].map((lang) => (
          <TouchableOpacity
            key={lang}
            onPress={() => changeLanguage(lang)}
            style={[
              styles.button,
              language === lang && styles.activeButton,
            ]}
          >
            <AppText style={styles.buttonText} weight="600">{lang.toUpperCase()}</AppText>
          </TouchableOpacity>
        ))}
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
    container: {
        padding: 20,
    },
    heading: {
        marginBottom: 10,
    },
    text: {
        marginBottom: 20,
    },
    languageSwitcher: {
        flexDirection: "row",
        gap: 10,
        marginTop: 20,
    },
    button: {
        padding: 10,
        backgroundColor: "#e5e7eb", 
        borderRadius: 8,
    },
    activeButton: {
        backgroundColor: "#3b82f6", 
    },
    buttonText: {
        color: 'black', 
    }
});
```

### 🧪 Verify Setup

If everything works, you should see text rendered with:
*  ✔ Typography applied
*  ✔ Locale-aware script detection
*  ✔ Proper line height
*  ✔ No warnings in console> 