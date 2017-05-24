# Buttons
|| Class  | Modifiers | Enhancers | Accessibility |
|---|---|---|---|---|
| _Block_ | `.tn-button` | `&--primary`, `&--default`, `&--subordinate`, `&--icon`, `&--danger`, `&--link`, `&--add` | `&.is-disabled`, `[disabled]` | `[role="button"]` |
| _Elements_ | `.tn-button__icon` (optional) |  | `&.tn-back-to-top`, `&.tn-icon-{icon}` | `[aria-label=""]` |

# Grouped Buttons
|| Class    | Modifiers | Enhancers | Accessibility |
|---|---|---|---|---|
| _Block_ | `.tn-button-group` |  | `&.is-disabled`, `[disabled]` | `[role="radiogroup"]` |
| _Elements_ | `.tn-button-group__button`  | `&--primary`  | `&.is-active`, `&.is-disabled`, `[disabled]` | `[role="radio"]`, `[aria-selected]` |


# Toggles
|| Class   | Modifiers | Enhancers | Accessibility |
|---|---|---|---|---|
| _Block_ | `.tn-toggle`    | `&--large` | `[role="checkbox"]`, `[aria-checked]`, `[aria-label]` |
| _Elements_ | `.tn-toggle__input`   |  |  |
| | `.tn-toggle__label` (optional)  |  | `&[data-activelabel]`,`&[data-inactivelabel]` |

# Contextual Menu
|| Class  | Required  | Modifiers | Enhancers |
|---|---|---|---|---|
| _Block_ | `.tn-contextual-menu` | true | | |
| _Elements_ | `.tn-contextual-menu__toggle` | true  |  | |
|| `.tn-contextual-menu__menu` | true | | |
|| `.tn-contextual-menu__menu-item` | true | | |
|| `.tn-contextual-menu__menu-link` | false | | |