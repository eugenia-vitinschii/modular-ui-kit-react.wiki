A customizable button component that supports various visual variants, sizes, and states (including dynamic loading indicators and disability). It extends standard HTML button attributes and seamlessly handles async states.

### MukButton Props API

| Prop | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `variant` | `UIButtonVariant` | `'primary'` | Visual style preset (`primary`, `secondary`, `danger`, `warning`, etc.). |
| `size` | `UISize` | `'lg'` | Button size dimensions (`sm`, `md`, `lg`). |
| `type` | `UIButtonType` | `'button'` | Native HTML button type (`button`, `submit`, `reset`). |
| `loading` | `boolean` | `false` | Displays a loading spinner and disables user interaction. |
| `disabled` | `boolean` | `false` | Disables the button and prevents click events. |
| `children` | `ReactNode` | — | Button label, icon, or nested content. |