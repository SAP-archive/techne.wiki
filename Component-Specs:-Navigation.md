# Navigation


## Contextual Menu
|| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ | `.tn-contextual-menu` | | | |
| _Elements_ | `.tn-contextual-menu__toggle` |  |  | `[aria-label]`,`[aria-haspopup="true"]`,`[aria-controls]` |
|| `.tn-contextual-menu__list` | | `.is-expanded`, `[aria-expanded="true"]` | `[id]` |
|| `.tn-contextual-menu__header` (optional) | | | |
|| `.tn-contextual-menu__listitem` | | | |
|| `.tn-contextual-menu__listlink` (optional) | | | |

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
| _Elements_| `.tn-tabs__tab` |   | `.is-selected`,`[aria-selected]` |  `[role="tab"]`,`[aria-controls]` |

|	| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-tabpanel`  	| `.is-hidden`,`[aria-hidden]`	| | `[role="tabpanel"]`, `[id]` |

## Action Bar
Composite component, uses [`.tn-button`](https://github.com/SAP/techne/wiki/Component-Specs:-Inputs#buttons)

|	| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-actionbar`  	| 	| | |
| _Elements_| `.tn-actionbar__nav`|   | | |
|			| `.tn-actionbar__title`|  	| |  |
|			| `.tn-actionbar__actions`|  	| | `[aria-live]` |