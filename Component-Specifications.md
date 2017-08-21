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

# Conveyances

## Spinner
|	| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-spinner`  	| 	| | |
| _Elements_| `.tn-spinner__circle`|   | | |

## Hints
|	| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-hint`  	| `&--up`,`&--right`	| | |
| _Elements_| `.tn-hint__icon`|   | | `[aria-label]`,`[aria-describedby]` |
|			| `.tn-hint__text`|  	|  | `[id]`,`[role="tooltip"]`[^](https://www.w3.org/TR/wai-aria/roles#tooltip) |

## Tooltip
|	| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-tooltip`  	| `&--up`,`&--right`	| | `[id]`,`[role="tooltip"]`[^](https://www.w3.org/TR/wai-aria/roles#tooltip) |
| _Elements_| `.tn-tooltip__text `|  	|  |  |

## Popover
|	| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-popover`  	| | | `[id]`,`[role="tooltip"]`[^](https://www.w3.org/TR/wai-aria/roles#tooltip) |
| _Elements_| `.tn-popover__title `|  	|  |  |
|| `.tn-popover__text `|  	|  |  |



## Statuses
|	| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-status`  	| `&--inactive`,`&--success`,`&--warning`,`&--error`	| | |
| _Block_ 	| `.tn-badge`  	| `&--inactive`,`&--success`,`&--warning`,`&--error`	| | |

