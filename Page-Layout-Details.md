# UI and APP

The `tn-ui` component is the highest layout level and comprises site shell containers. Generally, content and links in the `__header` and `__footer` will affect the entire page or go offsite. The `app` container content will most often affect the container itself.  The `__overlay` container is available for modals that must block the entire UI.

```
.tn-ui
    .tn-ui__header
    .tn-ui__app
    .tn-ui__footer
    .tn-ui__overlay
```

Both the header and footer containers can be locked in position, background colors and heights can be customized.

The `tn-app` provides the layout structure for an optional `__sidebar` and a `__main` content area. This is the app level content that could easily stand on its own outside of the UI structure. Sidebar navigation will mostly affect the contents of the main app area. When the UI is fixed, the app containers will scroll the contents within.

```
.tn-app
    .tn-app__sidebar
    .tn-app__main
```

The sidebar has default behavior to minimize itself at small screen sizes, a hover opens to full size. The width of both minimized and regular widths of the sidebar and background color can be customized.







# Block components
The main application area (`.app__main`) does not include padding by default. It is a big empty box so you must be aware of how elements fit together. Only block components should be used as direct descendants.

**Page**
- `.tn-action-bar`
- `.tn-toolbar`

**Content**
- `.tn-card-group`
- `.tn-container`
- `.tn-table`
- `.tn-tree`

Most commonly, use `.tn-container` around rows of content to get the proper padding on each side. 

# Template types
| Template | Use | Examples |
|---|---|---|
| Dashboard | Highlights, stats, collection entry |  | 
| Collection | Display structured data suited to table, tree |  _Orders, Customers, Coupons_ |
| Catalog | Display structured data suited to cards | _Velocity Templates_ |
| Item Details | Details and CRUD operations for an items | _Order detail, Customer detail_ |