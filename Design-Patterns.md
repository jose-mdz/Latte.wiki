Design patterns all over the framework allows us to have a magnificent level of code maintenance.

## LatteNamespace Pattern
Write all your code under the `latte` namespace. This will make your coding easier.
```typescript
module latte {

    /**
     * Your code goes here
     */
    export class MyClass extends MySuperClass {


    }

}
```

## ClassRegions Pattern
This pattern is all about finding the right peace of code in no time. Always, Always refactor your code to adapt to this pattern, even if your class is relatively small. 

Navigation through this regions is super effective using your IDE's keyboard shortcuts of code folding.

```typescript
/**
 * Don't forget the class main documentation
 */
export class MyClass {

    //region Static
    //endregion

    //region Fields
    //endregion

    /**
     * Creates the object
     */
    constructor() {

    }

    //region Private Methods
    //endregion

    //region Methods
    //endregion

    //region Events
    //endregion

    //region Properties
    //endregion

    //region Components
    //endregion

}
```

## LazyInstantiation Pattern
This is a popular one, and makes better usage of memory. This is the best recommendation for creating components that affect DOM.

```typescript
    /**
     * Field for button property
     */
    private _button: ButtonItem;

    /**
     * Gets the button
     *
     * @returns {ButtonItem}
     */
    get button(): ButtonItem {
        if (!this._button) {
            let lazy: ButtonItem = this._button = new ButtonItem("My Button");
        }
        return this._button;
    }
```

## EmptyConstructor Pattern
Generally keep in mind that objects in your designs should avoid required arguments in the constructor. 

There are many reasons for this, but a general rule of thumb is, make use of the **LazyInstantiation** pattern in order to keep memory clean, and hence, overall performance of the application.

```typescript
export class MyClass {

    /**
     * Empty Constructor!
     */
    constructor() {

    }
}
```

## Property Pattern
Generally make use of properties (getters and setters). Name the private field of the property like the property, prefixed with an underscore (`_`)

```typescript
    /**
     * Property field
     */
    private _name: string = null;
    
    /**
     * Gets or sets the value of a property named name.
     *
     * @returns {string}
     */
    get name(): string{
        return this._name;
    }
    
    /**
     * Gets or sets the value of a property named name.
     *
     * @param {string} value
     */
    set name(value: string){
        this._name = value;
    }
```

## Event Pattern
Latte makes use of the `LatteEvent` class to manage its own internal events. Use **LazyInstantiation** for managing the events, and invoke them using a method named like the event, prefixed with `on`.

```typescript
    /**
     * Back field for event
     */
    private _somethingHappened: LatteEvent;
    
    /**
     * Gets an event raised when something happens
     *
     * @returns {LatteEvent}
     */
    get somethingHappened(): LatteEvent{
        if(!this._somethingHappened){
            this._somethingHappened = new LatteEvent(this);
        }
        return this._somethingHappened;
    }
    
    /**
     * Use this method to invoke the event.
     */
    onSomethingHappened(){
        if(this._somethingHappened){
            this._somethingHappened.raise();
        }
    }
```

As a general rule of thumb, **never subscribe to events** raised by the object where the code lives, instead, make use of the `onSomethingHappened` method.

```typescript
    /**
     * Use this method to invoke the event.
     */
    onSomethingHappened(){
        if(this._somethingHappened){
            this._somethingHappened.raise();
        }
       
        // Here goes the code to react to this event, within the object.
    }
```

Even when dealing with an inherited event.


```typescript
    /**
     * Override.
     */
    onSomethingHappened(){
        super.onSomethingHappened();
       
        // Here goes the code to react to this event, within the object.
    }
```

## PropertyChanged Pattern
Useful for reacting to changes of properties.

```typescript
    /**
     * Property field
     */
    private _name: string = null;
    
    /**
     * Gets or sets the value of a property named name.
     *
     * @returns {string}
     */
    get name(): string{
        return this._name;
    }
    
    /**
     * Gets or sets the value of a property named name.
     *
     * @param {string} value
     */
    set name(value: string){
    
        // Check if value changed
        let changed: boolean = value !== this._name;
        
        // Set value
        this._name = value;
        
        // Trigger changed event
        if(changed){
            this.onNameChanged();
        }
    }
    
    /**
     * Back field for event
     */
    private _nameChanged: LatteEvent;
    
    /**
     * Gets an event raised when the value of the name property changes
     *
     * @returns {LatteEvent}
     */
    get nameChanged(): LatteEvent{
        if(!this._nameChanged){
            this._nameChanged = new LatteEvent(this);
        }
        return this._nameChanged;
    }
    
    /**
     * Raises the <c>name</c> event
     */
    onNameChanged(){
        if(this._nameChanged){
            this._nameChanged.raise();
        }
    }
```