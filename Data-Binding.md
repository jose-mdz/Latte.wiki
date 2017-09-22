This is one of the coolest features of latte.

Data Binding in latte comes down to two types of binding:

- Single. Handled by the `ValueSingleDataBind` class. Binds the value of two objects.
- Double. Handled by the `ValueDataBind` class.

DataBinding is automagically implemented on some parts of the framework, like the `DataRecordFormItem` class.

## Actors
An actor is represented by the `DataBindActor` and its composed of the following items:
- Object.
- Name of a property in the object.
- Type of the property in the object.
- Event that handles change in the property value.

## Single Data Bind
Single means, that a value is watched on the source actor and applied to the target actor.

## Double Data Bind
This is the most powerful bind, since it goes both ways.

## Example
```typescript
/****
 * Class implementing the PropertyChanged Pattern
 */
class NamedObject{

    constructor(name){
      this.name = name;
    }

    private _name: string = null;
    
    get name(): string{
        return this._name;
    }
    
    set name(value: string){
        let changed: boolean = value !== this._name;
        this._name = value;
        if(changed){
            this.onNameChanged();
        }
    }
    
    private _nameChanged: LatteEvent;
    
    get nameChanged(): LatteEvent{
        if(!this._nameChanged){
            this._nameChanged = new LatteEvent(this);
        }
        return this._nameChanged;
    }
    
    onNameChanged(){
        if(this._nameChanged){
            this._nameChanged.raise();
        }
    }
}

let a = new NamedObject("Hello");
let b = new NamedObject("World");

let bind = new ValueDataBind(
   new DataBindActor(a, 'name', DataBindValueType.STRING),
   new DataBindActor(b, 'name', DataBindValueType.STRING),
);

// Assign a name
a.name = "Yoyo";

// b is updated
console.log(b.name)

// Assign to b
b.name = "Heyhey";

// a is updated
console.log(a.name)

```