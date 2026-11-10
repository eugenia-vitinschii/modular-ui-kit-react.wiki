A compact status and indicator component used to highlight metadata, counts, or categorical states. It supports multiple visual variants, predefined sizing options, custom icon slots for SVGs or React elements, and automatic text styling via `MukText`.

#### MukBadge Props

| Prop | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `variant` | `UITextVariant` | `'primary'` | Visual style preset (`primary`, `secondary`, `danger`, `warning`, `success`, `muted`). |
| `size` | `UISize` | `'md'` | Component size scale (`'sm'`, `'md'`, `'lg'`). |
| `text` | `ReactNode` | — | The text content displayed inside the badge. |
| `icon` | `ReactNode` | — | Optional slot for an icon (SVG, graphic, or icon component) rendered before the text. |