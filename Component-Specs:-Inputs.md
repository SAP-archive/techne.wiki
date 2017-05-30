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

## Toggles
|| Class   | Modifiers | States | Accessibility |
|---|---|---|---|---|
| _Block_ | `.tn-toggle`    | `&--large` | `[aria-checked="true"]` | `[role="checkbox"]`,`[aria-label]`|
| _Elements_ | `.tn-toggle__input`   |  |  |
| | `.tn-toggle__label` (optional)  |  | `&[data-activelabel]`,`&[data-inactivelabel]` |

## Selects