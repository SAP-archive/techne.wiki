Techné Code Style Guide outline the basic rules of a user interface development throughout the product without exception. 
These are the living best practices of User Interface developers which are aimed  to ensure quality and consistency across all products.

## UI Design Guide
* Library versions alignment
* No library modification, only overriding
* No inline styles
* Use implemented automated prefixes
* Icon font consistency (to ensure that an automated task within the build tool chain can be used)

## Code Style Guide
* Proper indentation of code, 4 spaces, on html markup as well as less code.

    HTML Example

    ```html
    <div class="class-name">
        <div class="child-class">
            <div class="child-class">
                <!-- content -->
            </div>
        </div>
    </div>
    ```
 
    Less Example

    ````less
    .parent-class {
        .child-class {
            .child-class {
                //definitions
            }
        }
    }
    ```
 
* Avoid at inline styles on the html markup. With the valid exception of dynamic images, to take advantage of CSS image features.

* No unnecessary classes that result in code bloat
 
* Use kabob case for class name 
    ```less
    .this-is-a-class { 
        // definitions 
    }
    ```
 
* Avoid deep nesting of less/css. Should not to exceed 3 levels unless absolutely necessary.
 
* Use variables for colors. Try to use existing variables as much as possible the if the color is slightly off check with design to minimize the creation of new vars. 

* Use combined definitions where possible

    Don't

    ```less
    .class-name{
        padding-top: 10px;
        padding-left: 5px;
        padding-right: 5px;
        padding-bottom: 15px; 
    }
    ```

    Do

    ```less 
    .class-name{
        padding: 10px 5px 15px 5px; 
    }
    ```