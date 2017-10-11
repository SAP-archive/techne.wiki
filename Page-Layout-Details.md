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