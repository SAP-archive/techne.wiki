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

## Status
An action can have the following status

| Status | Description |
|---|---|
| Normal | The default state of the action. Using an [Primary Action](https://github.com/SAP/techne/wiki/Colors#palette-details) color |
| Hover | Light change of color/background color when cursor is hovering. Use a shade of the [Primary Action](https://github.com/SAP/techne/wiki/Colors#palette-details) color  |
| Focused | Signal to the user the current button have the focus. Use a visual effect like glow or a visible border. |
| Active | Only when pressed. It should signal the action is been pressed. Use a shade of [Primary Action](https://github.com/SAP/techne/wiki/Colors#palette-details) color |
| Disabled | The action should be visually less prominent. It cannot be clicked or focused. |

### Actions Priority

When two or more **Actions** are displayed together, the **most important action** will be the **Standard type** and all **others** are **Flat**. 

1. Multiple buttons on the **Action Bar**

    In this case there is no most important action, so all actions are **Flat**<br/>
    ![image](https://user-images.githubusercontent.com/22662903/28309639-44dddd9c-6baa-11e7-825f-e29428ab06d8.png)

    As well when all the actions are under the **Actions Menu**<br/>
    ![image](https://user-images.githubusercontent.com/22662903/28309677-635800b8-6baa-11e7-9f74-27785ec0d6af.png)

3. Save/Cancel
    
    In this case the "Save" action is most important so it will use the **Standard** type<br/>
    ![image](https://user-images.githubusercontent.com/22662903/28309743-9b8f77ea-6baa-11e7-9a6d-1016e091eb93.png)

    Same if the Save/Cancel combination is uses on a Modal<br/>
    ![image](https://user-images.githubusercontent.com/22662903/28309766-b6809a02-6baa-11e7-9386-6f6b8656cee7.png)

    When there is more than two actions for only one can be the most important<br/>
    ![image](https://user-images.githubusercontent.com/22662903/28309825-d95dcf54-6baa-11e7-8275-1d94b11a2b30.png)


## Visuals + Sizes + Spacing

![techne_2 0_square button guidelines](https://user-images.githubusercontent.com/28761982/28639951-b3b809f2-720f-11e7-8127-88933af63df0.png)
![techne_2 0_text button w icon](https://user-images.githubusercontent.com/28761982/28639953-b4888410-720f-11e7-87d3-1790e10fae1b.png)
![techne_2 0_text buttons](https://user-images.githubusercontent.com/28761982/28639952-b3c832fa-720f-11e7-9b1b-1d4c0e0a3df7.png)

