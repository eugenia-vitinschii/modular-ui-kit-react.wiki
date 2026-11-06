A dedicated feedback component designed to display empty data states, missing content, or search results that yielded no matches. It supports customizable titles, descriptions, sizing constraints, visual variants, and a custom action slot for user recovery actions (such as buttons or links).


#### MukEmptyState Props

| Prop | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `title` | `string` | `"No data available"` | The main heading of the empty state (rendered as an `h3` subheading). |
| `description` | `string` | `"There is nothing to display here at the moment. Please try refreshing the page"` | Explanatory text guiding the user on what happened or what to do next. |
| `variant` | `UIEmptyStateVariant` | `'secondary'` | Visual style preset (`secondary`, `primary`). |
| `width` | `string \| number` | — | Component width (handled by `formatSize`, supports numbers for `px` or string values like `"100%"`). |
| `height` | `string \| number` | — | Component height (also handled via `formatSize`). |
| `action` | `ReactNode` | — | Slot for interactive actions (e.g., a "Create Project" or "Refresh" button). |