# Animations

AppText supports text animations out of the box.

## 🎹 Typewriter Animation
```bash
<AppText
  animation="typewriter"
  animationDelay={100}
  animationDuration={2000}
>
  Welcome to AppText
</AppText>

## ✨ Fade
```bash
<AppText animation="fade">
  Loading complete
</AppText>
```
## ➡ Slide
```bash
<AppText animation="slide" slideFrom="left">
  Hello!
</AppText>
```

## 🔍 Scale
```bash
<AppText animation="scale">
  Zoom In
</AppText>
```

## ⚙ Animation Props
| Prop              | Description                       |
| ----------------- | --------------------------------- |
| animation         | typewriter / fade / slide / scale |
| animationDelay    | start delay                       |
| animationDuration | speed                             |
| slideFrom         | left / right / top / bottom       |
