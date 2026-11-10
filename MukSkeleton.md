A lightweight loading placeholder component designed to mimic the layout of actual content while data is being fetched. It supports different preset shapes (`text`, `circle`, `rectangular`), custom sizing constraints, and an optional animation shimmer effect.

#### MukSkeleton Props

| Prop | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `type` | `UISkeletonType` | `'text'` | Preset visual shape (`'text'`, `'circle'`, `'rectangular'`). Automatically matches `width` and `height` if set to `'circle'`. |
| `shimmer` | `boolean` | `true` | Enables or disables the glowing loading animation effect. |
| `width` | `string \| number` | — | Explicit width of the skeleton (supports numbers for `px` or custom CSS values like `"100%"`). |
| `height` | `string \| number` | — | Explicit height of the skeleton. |