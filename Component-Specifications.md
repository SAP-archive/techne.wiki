# Buttons
|| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ | `.tn-button` | `&--primary`, `&--default`, `&--subordinate`, `&--icon`, `&--danger`, `&--link`, `&--add` | `&.is-disabled`, `[disabled]` | `[role="button"]` |
| _Elements_ | `.tn-button__icon` (optional) | `&--back-to-top`  | `&.tn-icon-{icon}` | `[aria-label=""]` |

# Grouped Buttons
|| Class    | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ | `.tn-button-group` |  | `&.is-disabled`, `[disabled]` | `[role="radiogroup"]` |
| _Elements_ | `.tn-button-group__button`  | `&--primary`  | `&.is-active`,`&.is-disabled`,`[disabled]`,`[aria-selected="true"]` | `[role="radio"]` |

# Toggles
|| Class   | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ | `.tn-toggle`    | `&--large` | `[aria-checked="true"]` | `[role="checkbox"]`,`[aria-label]`|
| _Elements_ | `.tn-toggle__input`   |  |  |
| | `.tn-toggle__label` (optional)  |  | `&[data-activelabel]`,`&[data-inactivelabel]` |

# Contextual Menu
|| Class  | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ | `.tn-contextual-menu` | | | |
| _Elements_ | `.tn-contextual-menu__toggle` |  |  | `[aria-label]`,`[aria-haspopup="true"]`,`[aria-controls]` |
|| `.tn-contextual-menu__menu` | | .is-expanded, `[aria-expanded="true"]` |  |
|| `.tn-contextual-menu__menu-item` | | | |
|| `.tn-contextual-menu__menu-link` (optional) | | | |