Design patterns all over the framework allows us to have a magnificent level of code maintenance.

## ClassRegions Pattern
This pattern is all about finding the right peace of code in no time.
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