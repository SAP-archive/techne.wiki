# Buttons
|| Class  | Required  | Modifiers | Enhancers | Accessibility |
|---|---|---|---|---|---|
| _Block_ | `.tn-button`  | true  | `&--primary`, `&--default`, `&--subordinate`, `&--icon`, `&--danger`, `&--link`, `&--add` | `&.is-disabled`, `[disabled]` | `[role="button"]` |
| _Elements_ | `.tn-button__icon` | false  |  | `&.tn-back-to-top`, `&.tn-icon-{icon}` | `[aria-label=""]` |

# Grouped Buttons
|| Class  | Required  | Modifiers | Enhancers | Accessibility |
|---|---|---|---|---|---|
| _Block_ | `.tn-button-group`  | true  |  | `&.is-disabled`, `[disabled]` | `[role="radiogroup"]` |
| _Elements_ | `.tn-button-group__button` | true  | `&--primary`  | `&.is-active`, `&.is-disabled`, `[disabled]` | `[role="radio"]`, `[aria-selected]` |


# Toggles
|| Class  | Required  | Modifiers | Enhancers |
|---|---|---|---|---|
| _Block_ | `.tn-toggle`  | true  | `&--large` |  |
| _Elements_ | `.tn-toggle__input` | true  |  |  |
| | `.tn-toggle__label` | false  |  | `&[data-activelabel]`,`&[data-inactivelabel]` |

# Contextual Menu
|| Class  | Required  | Modifiers | Enhancers |
|---|---|---|---|---|
| _Block_ | `.tn-contextual-menu` | true | | |
| _Elements_ | `.tn-contextual-menu__toggle` | true  |  | |
|| `.tn-contextual-menu__menu` | true | | |
|| `.tn-contextual-menu__menu-item` | true | | |
|| `.tn-contextual-menu__menu-link` | false | | |