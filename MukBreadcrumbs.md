A navigation breadcrumb trail component that renders the current page hierarchy with router links, a back-navigation icon button, and automatic hiding on the root path (`/`).

#### MukBreadcrumbs Props

| Prop | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `items` | `BreadcrumbItem[]` | — | Yes | Ordered array of breadcrumb objects (`{ label: string; to: string }`) representing the navigation path. |