# Navigation


## Contextual Menu
|| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ | `.tn-contextual-menu` | | | |
| _Elements_ | `.tn-contextual-menu__toggle` |  |  | `[aria-label]`,`[aria-haspopup="true"]`,`[aria-controls]` |
|| `.tn-contextual-menu__menu` | | `.is-expanded`, `[aria-expanded="true"]` | `[id]` |
|| `.tn-contextual-menu__menu-item` | | | |
|| `.tn-contextual-menu__menu-link` (optional) | | | |

## Pagination
|	| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-pagination`  	| 	| | |
| _Elements_| `.tn-pagination__item`|  | | `[aria-setsize]`,`[aria-posinset]` |
|| `.tn-pagination__link` |  `&--prev`,`&--next`  | `&.is-disabled`, `.is-active` | `[aria-label]` |

## Tabs
|	| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-tabs`  	| `&--centered`	| | `[role="tablist"]` |
| _Elements_| `.tn-tabs__tab` |   | `.is-selected`,`[aria-selected="true"]` |  `[role="tab"]`,`[aria-controls]` |

|	| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-tabpanel`  	| `.is-hidden`,`[aria-hidden]`	| | `[role="tabpanel"]`, `[id]` |



