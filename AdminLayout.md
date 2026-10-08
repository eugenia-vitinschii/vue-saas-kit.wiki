The root application shell for your SaaS dashboard. It features a collapsible sidebar with automated navigation rendering, a sticky top header with built-in collapse triggers and user profile support, and flexible content slotting.

#### Features & Highlights
* **Collapsible Sidebar:** Supports smooth toggling with an interactive collapse/expand button in the header.
* **Auto-rendered Navigation:** Pass a simple `menu` array to automatically generate nav links with optional icons and badges, or pass custom markup via slots.
* **User Profile Header:** Built-in support for displaying user avatars, names, and roles out of the box.
* **Extensible Slots:** Custom slots for `logo`, `nav`, `header-left`, and main page content.


#### Type Definitions

```ts
export interface MenuItem{
   id: string
   label: string
   icon?: string
   to?: string
   badge?: string | number
   children?: MenuItem[]
}
export interface UserProfile{
   name: string
   email?: string
   avatar?: string
   role?: string
}
```

#### Props

```ts
const props = withDefaults(
   defineProps<{
      menu?: MenuItem[]
      user?: UserProfile
      collapsible?: boolean
   }>(),
   {
      collapsible: true
   }

)
```
#### Slots

| Slot Name | Description |
| :--- | :--- |
| `logo` | Custom logo or app title in the sidebar header. |
| `nav` | Overrides the default menu list rendering. |
| `header-left` | Custom components (breadcrumbs, quick actions) next to the toggle button. |
| `default` | Main layout content slot for your page views. |
