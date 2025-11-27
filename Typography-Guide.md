# 📘 Typography Guide

AppText provides a theme-aware, scalable, script-friendly typography system.

## 📚 Built-in Variants
# Typography Variants

## Legacy Variants

| Variant   | Category | Typical Use |
|-----------|----------|-------------|
| H1        | Legacy   | Main page titles, primary headers |
| H2        | Legacy   | Section titles, major content dividers |
| H3        | Legacy   | Subsection titles |
| H4        | Legacy   | Card titles, widget headers |
| H5        | Legacy   | Fine print titles, minor labels |
| H6        | Legacy   | Smallest section labels |
| Title     | Legacy   | Standard component titles |
| Subtitle  | Legacy   | Secondary component information, descriptors |
| Body      | Legacy   | Main paragraph text, standard content |
| Caption   | Legacy   | Footer text, hints, image captions |
| Code      | Legacy   | Monospace text, code snippets |

## MD3 (Material Design) Variants

| Variant         | Category | Typical Use |
|-----------------|----------|-------------|
| DisplayLarge    | MD      | Hero screens, biggest titles |
| DisplayMedium   | MD      | Large screen headlines |
| DisplaySmall    | MD      | Large headlines in compact spaces |
| HeadlineLarge   | MD      | Key screen headers |
| HeadlineMedium  | MD      | Major section headings |
| HeadlineSmall   | MD      | Subsection headings |
| TitleLarge      | MD      | Headers, navigation bar titles |
| TitleMedium     | MD      | Standard component titles, tab labels |
| TitleSmall      | MD      | Small link text, button subtitles |
| BodyLarge       | MD      | Primary content text, paragraph copy |
| BodyMedium      | MD      | Standard content text, list items |
| BodySmall       | MD      | Auxiliary body text, help messages |
| LabelLarge      | MD      | Primary text in components like buttons and menus |
| LabelMedium     | MD      | Text in smaller components like chips |
| LabelSmall      | MD      | Minimal text, helper text, timestamps |

## Usage
```bash
<AppText.DisplayLarge>Display Large</AppText.DisplayLarge>
<AppText.DisplayMedium>Display Medium</AppText.DisplayMedium>
<AppText.DisplaySmall>Display Small</AppText.DisplaySmall>
<AppText.HeadlineLarge>Headline Large</AppText.HeadlineLarge>
<AppText.HeadlineMedium>Headline Medium</AppText.HeadlineMedium>
<AppText.HeadlineSmall>Headline Small</AppText.HeadlineSmall>
<AppText.TitleLarge>Title Large</AppText.TitleLarge>
<AppText.TitleMedium>Title Medium</AppText.TitleMedium>
<AppText.TitleSmall>Title Small</AppText.TitleSmall>
<AppText.BodyLarge>Body Large</AppText.BodyLarge>
```

## 🎯 Script-aware Line Height

AppText automatically adjusts typography for scripts like:
* Latin (en, es, fr)
* Arabic (ar)
* Devanagari (hi)
* Tamil (ta)
* Thai (th)

This prevents clipped or misaligned text.

## 📱 Responsive Scaling

AppText uses:
* Pixel ratio normalization
* Width-based adjustments
* Minimum & maximum scale thresholds

Ensures consistent design on:
* iPhone SE
* mid-range Android
* tablets
