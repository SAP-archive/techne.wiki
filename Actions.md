Are components that perform an "action" when clicked, tapped.

## Variants
Two main variants are used depending on the visual emphasis required.

| Variant | Description |
|---|---|
| Flat | Flat buttons have a transparent background. Displaying only the label. The normal Dimensions will be preserved to have a sufficient clickable/tapable area |
| Standard | Have a contrasting background increasing the **Visual Weight** for the component |

## Common UX Elements
![image](https://user-images.githubusercontent.com/22662903/28011396-742951e2-6562-11e7-83ba-c92c302203b2.png)

| Element | Description |
|---|---|
| Button | The main element and clickable area  |
| Caption | Short text describing the action that will be perform on click/tap; for example: **Save**, **Cancel** |
| Icon | Visual representation of the action, can used alone or along with the **Caption** |

## Wireframes
The Comon UX Elements and dimensions can be combined 

![image](https://user-images.githubusercontent.com/22662903/27916218-b957c66a-6268-11e7-8b4d-af0ffa69f80c.png)

| Combination | Usage |
|---|---|
| Button + Caption | Most common action. |
| Button + Caption + Icon | Adds a easy recognisable visual representation for the action along with the label. This type of icon can be displayed vertically, getting the icon a most prominent place |
| Button + Icon | Only a visual representation of the action is displayed. Use with care since there is no textual information and users may not recognise the icon right away. |



## Status
An action can have the following status

| Status | Description |
|---|---|
| Normal | The default state of the action. Using an [Primary Action](https://github.com/SAP/techne/wiki/Colors#palette-details) color |
| Hover | Light change of color/background color when cursor is hovering. Use a shade of the [Primary Action](https://github.com/SAP/techne/wiki/Colors#palette-details) color  |
| Focused | Signal to the user the current button have the focus. Use a visual effect like glow or a visible border. |
| Active | Only when pressed. It should signal the action is been pressed. Use a shade of [Primary Action](https://github.com/SAP/techne/wiki/Colors#palette-details) color |
| Disabled | The action should be visually less prominent. It cannot be clicked or focused. |

## Spacing
Using the spacing system documented on https://github.com/SAP/techne/wiki/Spacing-Design-specs

![image](https://user-images.githubusercontent.com/22662903/28012218-681c4f96-6565-11e7-901f-c7c8b10bbbd0.png)
