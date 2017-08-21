# Inputs

## Buttons
|| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ | `.tn-button` | `&--primary`, `&--default`, `&--subordinate`, `&--icon`, `&--danger`, `&--link`, `&--add` | `&.is-disabled`, `[disabled]` | `[role="button"]` |
| _Elements_ | `.tn-button__icon` (optional) | `&--back-to-top`  | `&.tn-icon-{icon}`° | `[aria-label=""]` |

° Note: This is a required child of `.tn-button--icon` more than a state.

## Grouped Buttons
|| Class    | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ | `.tn-button-group` |  | `&.is-disabled`, `[disabled]` | `[role="radiogroup"]` |
| _Elements_ | `.tn-button-group__button`  | `&--primary`  | `&.is-active`,`&.is-disabled`,`[disabled]`,`[aria-selected="true"]` | `[role="radio"]` |



## Forms Layout
|| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-form`  	|  | | |
| _Elements_| `.tn-form__set` (optional) |   | `&.has-error`, `&.is-disabled`, `[disabled]`, `[readonly]`, `.is-readonly` | |
|       | `.tn-form__group`|   | `.has-error`, `&.is-disabled`, `[disabled]`, `[readonly]`, `.is-readonly` | |
|	| `.tn-form__label` (optional) |  	| `&.is-required` | `[for]` |
|	| `.tn-form__tooltip` (optional) |  `&--align-right`	|  | |
|	| `.tn-form__control`|  	| `&.is-valid`, `.is-required`, `[required]`, `[readonly]` | `[id]`, `[aria-describedby]`, `[aria-label]` |
|	| `.tn-form__message` (optional) | `&--help` | `&.is-error` | `[id]` |


## Inputs
|| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-input-group`  | |  |  |
| 	| `.tn-input-group__addon`  | `&--btn-up`,`&--btn-down` |  | `[role="checkbox"]`, `[aria-label]` |


## Toggles
|| Class   | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ | `.tn-toggle`    | `&--large` | `[aria-checked="true"]` | `[role="checkbox"]`,`[aria-label]`|
| _Elements_ | `.tn-toggle__input`   |  |  |
| | `.tn-toggle__label` (optional)  |  | `&[data-activelabel]`,`&[data-inactivelabel]` |

## Selects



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


# Collections


## Lists
|	| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-list-group`  	| 	| | |
| _Elements_| `.tn-list-group__item`|   | | |


## Cards

|	| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-card-group`  	| 	|  |  |
| _Elements_| `.tn-card-group__footer`|   | | |


|	| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-card`  	| `&--full-width`, `&--stacked`, `&--button`, `&--media`| `.is-disabled`,`[disabled]`, `.is-inactive` | `[role="button"]` |
| _Elements_| `.tn-card__content`|   | | |
| | `.tn-card__media`| `&--vertical`,`&--padded`  | | |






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


# Flows

## Zoom
|	| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ 	| `.tn-zoom`  	| 	| | |
| _Elements_| `.tn-zoom__media`|   | | |
|			| `.tn-zoom__action`|  	| | |