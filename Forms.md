Forms are basic components of every application used for asking input of some sort, and latte has powerful forms tools. In order to understand this tools you should get a grasp of the following:

- [ValueItem](https://github.com/menendezpoo/Latte/wiki/Forms#valueitem). Basic items who represent a value of a specific type.
- [InputItem](https://github.com/menendezpoo/Latte/wiki/Forms#inputitem). Basic items who compose inputs in a form.
- [FormItem](https://github.com/menendezpoo/Latte/wiki/Forms#formitem). A form is composed of input items. 
- [FormView](https://github.com/menendezpoo/Latte/wiki/Forms#formview). Wraps the `FormItem` to use it as a `View`.

#ValueItem

The class `ValueItem` is specifically design for items that represent a value of some type. For example, a text boxes are used to represent strings, checkboxes are used for represent booleans and so on. 

You may write new implementation of `ValueItem` to enrich your application, or use one of the already implemented.

**ValueItem Example 1**:  Basic implementation of a checkable item.
```typescript
/*
 * Implement a value item for booleans
 */
class MyValueItem extends ValueItem<boolean>{
  /**
   * Creates the item
   */
  constructor(){
    super();
    this.addEventListener('click', () => this.value = !this.value);
  }
  /**
   * Override
   */ 
  onValueChanged(){
    super.onValueChanged();

    // If value is true, set class
    this.ensureClass('checked', this.value);
  }

  /**
   * Override
   */ 
  serialize(): string{
    return this.value ? "1" : "0";
  }

  /**
   * Override
   */ 
  unserialize(value: string){
    this.value = !!parseInt(value);
  }
  
  /**
   * Override
   */
  onGetValueString(){
    return this.value("Yes", "No");
  }
}
```
This example features the following parts:
- **Click handling**. Whenever the user clicks the item, the value will be alternated to its opposite value.
- **Value changed**. Adds or removes the `checked` class to display accordingly visuals.
- **Value as a string**. Returns a `string` representation of the value of the control.
- **Serialization**. Returns the value as a serialized string (for storing in database).
- **Unserialization**. Sets the value of the control from a serialized string.

#InputItem