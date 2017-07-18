The **Action Bar** facilitates the user 3 main functions:
1. Display the current location in the application or flow
2. Navigate "back" when entering into object details, from a **Collection**
3. Perform global **Actions** for the object the page is representing

### Action Bar main Elements

The **Action Bar** Is located at the top of the page. It shows the user the present location on the **Location Element**. Serves as a navigation element with the **Back Button**. Can have **Actions** on the Page, that perform over the whole content of the page, the **Actions Element**

![image](https://user-images.githubusercontent.com/22662903/27581106-f34b7dd2-5b2c-11e7-8908-fc92f278f516.png)

| Element | Description |
|---|---|
| **Back Button** | Navigate the user back to the previous screen/step in the navigation hierarchy | 
| **Location Element** | Display the Current location in form of a Page title. Can display Steps in a Step-flow | 
| **Actions Element** | Display Actions that perform an action on the object the page is representing. Can display also "Save/Cancel" actions when content of the page is modified | 

#### Mobile use case and behaviour

The **Tablet** inflection stays the same as desktop.

For **Mobile** phones:

The **Action Bar** will be divided in two: 
    - **Top part**: containing **Back Button** and **Location Element**
    - **Bottom part**: containing the **Action Element**
    
![image](https://user-images.githubusercontent.com/22662903/28206834-cc4c1f08-6887-11e7-82c9-97daa95aa264.png)

### Back Button Behaviour
The **Back Button** is only used, in the case where the user navigates from a **Collection** on screen to the **Object Details** page; in this case there is no option on any other **Navigation Component** to go **Back** to the **Collection**. That's why the **Back Button** is needed. Exemplified on the next wireframe

![image](https://user-images.githubusercontent.com/22662903/28316060-6d5bb818-6bc1-11e7-961a-b6563a957d0e.png)


### Uses cases and UX Elements behaviour

1. Only display the Page Title. The page title will be present at all times.
  ![image](https://user-images.githubusercontent.com/22662903/28120509-8450b828-6718-11e7-8e0e-2f9344f0b962.png) 

2. Display the Back button and the Page title
  ![image](https://user-images.githubusercontent.com/22662903/28120595-caaa2b88-6718-11e7-9e21-4db2c98a6d02.png) 

3. The page can have **Actions** that operates on the object the page is representing. There is a max of 4 actions to be shown. If the page have more use next case
  ![image](https://user-images.githubusercontent.com/22662903/28120683-04145376-6719-11e7-9985-d1cdc0be651e.png) 

    Also can be combined with the back button
    ![image](https://user-images.githubusercontent.com/22662903/28120998-0769c55a-671a-11e7-91ad-4195d89750fa.png)

4. The page have 5 or more actions. In this case the actions will be put under a "..." action that will display a **Actions Menu** with the list of the actions.

    ![image](https://user-images.githubusercontent.com/22662903/28120938-e228cd68-6719-11e7-95fa-fe8bd821c22d.png)

    Also can be combined with the back button
    ![image](https://user-images.githubusercontent.com/22662903/28121029-1c1201f2-671a-11e7-8b70-eddc585e9994.png)

5. Form. When the page presents a form. As soon as the user modifies any form field the options on the page will be switched by only **Cancel** and **Save** Buttons. After trigering one of the actions **Save** or **Cancel** the Action bar return to the original state.
  ![image](https://user-images.githubusercontent.com/22662903/28121054-3469ff0c-671a-11e7-9248-248163555b57.png)

6. Flow / Steps
  When the user is required to navigate multiple screen in a defined order. The **Location element** can display: how many steps the flow have; the current step with Page Title for that step.
   
      **First step**

      The **Previous** action is disabled. The  **Save** action is disabled when the flow goal is to create a new object. But when editing an object the **Save** action stays enabled at any step.

      ![image](https://user-images.githubusercontent.com/22662903/28211409-cd473450-689c-11e7-98e5-02fd2ee4f9dd.png)


      **Intermediate step**

      **Previous** and **Next** actions are enabled. **Save** behavior is the same as on **First Step**

      ![image](https://user-images.githubusercontent.com/22662903/28211432-ef681180-689c-11e7-9550-0d759ee67b16.png)

      **Final step**

      **Next** action is disabled. **Save** action is active.

      ![image](https://user-images.githubusercontent.com/22662903/28211448-009a8802-689d-11e7-9f08-a757d0534431.png)


      The **Steps indicators** on the **Location element** link to the corresponding screen.

      When validation is needed a particular step, before advancing to the next step: the **Next** action and the subsequent **Steps indicators** are disabled.
    
      ![image](https://user-images.githubusercontent.com/22662903/28211471-1de97c4c-689d-11e7-8264-ce15a7d16f67.png)

    
      When the screen is validated and the user can continue to the next step: the **Next** action and corresponding **Step indicator** are enabled.

      ![image](https://user-images.githubusercontent.com/22662903/28211484-2bd72d5e-689d-11e7-984c-9037c9899dfe.png)

      **Prototype Video for the flow behaviour**: [techne-action-bar.mp4.zip](https://github.com/SAP/techne/files/1147820/techne-action-bar.mp4.zip)

      **Note**: When the **Location** text is longer as the space given, it will be truncated as follows

      ![image](https://user-images.githubusercontent.com/22662903/28258278-ac469de6-6ad0-11e7-960d-ff10fb1d0044.png)
 

### Mobile use cases

| Wireframe | Wireframe |
|---|---|
| **1** <br/> ![image](https://user-images.githubusercontent.com/22662903/28207295-7b7de230-6889-11e7-8440-8e0ef3ea379f.png)| **2** <br/> ![image](https://user-images.githubusercontent.com/22662903/28206930-20ff2914-6888-11e7-94a8-ba202b807e89.png)|
| **3** <br/> ![image](https://user-images.githubusercontent.com/22662903/28207018-75900642-6888-11e7-8e0c-a44a4d32dc37.png)| **4** <br/> ![image](https://user-images.githubusercontent.com/22662903/28207053-8f1be52c-6888-11e7-99c8-03627c17b4e4.png) |
| **5** <br/> ![image](https://user-images.githubusercontent.com/22662903/28207101-b8424cd4-6888-11e7-97e4-be59ecc1b53d.png) | **6** <br/> ![image](https://user-images.githubusercontent.com/22662903/28207226-29093df6-6889-11e7-9344-cbbe6a66db94.png) |
