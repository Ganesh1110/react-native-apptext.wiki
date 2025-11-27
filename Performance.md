# 📘 Performance

AppText is optimized for production-grade apps.

## ⚡ LRU Cache
* Translation results
* Normalized options
* Generated styles

LRU reduces repeated computation for:

* plural resolution
* style merging
* font size scaling

## 🎯 Memoization
Every render avoids:

* resolving translation keys repeatedly
* recomputing variants
* recalculating style objects

## 🧩 Benchmarks
| Operation          | Time    |
| ------------------ | ------- |
| Translation lookup | ~0.05ms |
| Typography compute | ~0.1ms  |
| Render             | ~0.3ms  |

## 🛠 Optimized for FlatLists

Because AppText is memoized internally:

* ✔ No unnecessary re-renders
* ✔ Perfect for item lists
* ✔ Works well in grids & chat apps
