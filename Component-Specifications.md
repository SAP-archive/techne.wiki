# Actions
## Buttons
|| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ | `.tn-button` | `&--primary`, `&--default`, `&--subordinate`, `&--icon`, `&--danger`, `&--link`, `&--add` | `&.is-disabled`, `[disabled]` | `[role="button"]` |
| _Elements_ | `.tn-button__icon` (optional) | `&--back-to-top`  | `&.tn-icon-{icon}` | `[aria-label=""]` |

## Grouped Buttons
|| Class    | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ | `.tn-button-group` |  | `&.is-disabled`, `[disabled]` | `[role="radiogroup"]` |
| _Elements_ | `.tn-button-group__button`  | `&--primary`  | `&.is-active`,`&.is-disabled`,`[disabled]`,`[aria-selected="true"]` | `[role="radio"]` |

## Toggles
|| Class   | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ | `.tn-toggle`    | `&--large` | `[aria-checked="true"]` | `[role="checkbox"]`,`[aria-label]`|
| _Elements_ | `.tn-toggle__input`   |  |  |
| | `.tn-toggle__label` (optional)  |  | `&[data-activelabel]`,`&[data-inactivelabel]` |

## Contextual Menu
|| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ | `.tn-contextual-menu` | | | |
| _Elements_ | `.tn-contextual-menu__toggle` |  |  | `[aria-label]`,`[aria-haspopup="true"]`,`[aria-controls]` |
|| `.tn-contextual-menu__menu` | | `.is-expanded`, `[aria-expanded="true"]` | `[id]` |
|| `.tn-contextual-menu__menu-item` | | | |
|| `.tn-contextual-menu__menu-link` (optional) | | | |

# Forms
## Structure
|| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-form`  	|  | | |
| _Elements_| `.tn-form__group`|   | `.has-error`, `&.is-disabled`, `[disabled]`, `[readonly]` | |
|	| `.tn-form__label` (optional) |  	| `.is-required` | `[for]` |
|	| `.tn-form__tooltip` (optional) |  `&--align-right`	|  | |
|	| `.tn-form__field`|  	| `.is-valid`, `.is-required`, `[required]`, `[readonly]` | `[id]`, `[aria-describedby]`, `[aria-label]` |
|	| `.tn-form__hint` (optional) | `&--help` | `.is-error` | `[id]` |

## Inputs
|| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-input`  | `&--textbox`, `[type="textbox"]` | `&.is-disabled`, `[disabled]`, `[readonly]` |  |
| 	| `.tn-checkbox`  |  | `&.is-disabled`, `[disabled]`, `[readonly]`, `[aria-checked="true"]` | `[role="checkbox"]`, `[aria-label]` |
| | `.tn-radio`  |  | `&.is-disabled`, `[disabled]`, `[readonly]`, `[aria-checked="true"]` | `[role="radio"]`, `[aria-label]` |

## Selects

# Guidance & Indicators
## Tooltip
|	| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-tooltip`  	| `&--up`,`&--right`	| | `[role="tooltip"]`[^](https://www.w3.org/TR/wai-aria/roles#tooltip)|
| _Elements_| `.tn-tooltip__icon`|   | | `[aria-label]`,`[aria-describedby]` |
|			| `.tn-tooltip__text`|  	|  | `[id]` |

## Spinner
|	| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-spinner`  	| 	| | |
| _Elements_| `.tn-spinner__circle`|   | | |

# Navigation
## Pagination
|	| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-pagination`  	| 	| | |
| _Elements_| `.tn-pagination__item`|  | | `[aria-setsize]`,`[aria-posinset]` |
|| `.tn-pagination__link` |  `&--prev`,`&--next`  | `&.is-disabled`, `.is-active` | `[aria-label]` |



# Collections

## Lists
|	| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-list-group`  	| 	| | |
| _Elements_| `.tn-list-group__item`|   | | |
