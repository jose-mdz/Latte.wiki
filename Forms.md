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
  onGetValueString(){
    return this.value("Yes", "No");
  }
}
```
This example features the following parts:
- **Click handling**. Whenever the user clicks the item, the value will be alternated to its opposite value.
- **Value changed**. Adds or removes the `checked` class to display accordingly visuals.
- **Value as a string**. Returns a `string` representation of the value of the control.

#InputItem
InputItems are what Forms are composed of. 
- Input items are composed by a label and a value.
- They can be *read-only*.
- They can be horizontally or vertically oriented.
- They can visually indicate an **invalid** state.
- They may have a separator on the bottom to hint visual grouping.

InputItems are created by the kind of data you want them to represent. The following options are available for the `type` property of the item:

`type` Value |  Generated `ValueItem`  | More
-------------|-------------------------|------------
label        | `LabelValueItem`        | 
string       | `TextboxItem`           |
text         | `TextboxItem`           | Allows multiline text
password     | `TextboxItem`           | Hides passwords from screen
html         | `HtmlEditorItem`        |
number       | `TextboxItem`           | Allows only numeric values
integer      | `TextboxItem`           | Allows only integer values
float        | `TextboxItem`           | Allows only floating point values
boolean      | `CheckboxItem`          |
switch       | `SwitchItem`            | Visually different than checkboxes
date         | `DatePickerItem`        | Hides time
time         | `TimePickerItem`        |
datetime     | `DatePickerItem`        |
enumeration  | `ComboItem`             | Must specify `options`
combo        | `ComboItem`             | Must specify `options`
radio        | `RadioGroup`            | Must specify `options`
flags        | `FlagsValueItem`        | Must specify `options`
color        | `ColorValueItem`        | 
record       | `DataRecordValueItem`   | Must specify `recordType`, `suggestionLoader`


**InputItem Example 1**. Create an input item for a string.
```typescript
// Input for prompting the user with its name.
let input = new InputItem(
  "Enter your name",
  'string',
  'John Doe');
```

**InputItem Example 2**. Create an `InputItem` for a custom `ValueItem`.
```typescript
// MyValueItem is useful for asking for a special value
let customValueItem = new MyValueItem();

// Create InputItem for special value
let inputItem = InputItem.fromItem("Enter your special value", customValueItem);
```


#FormItem & FormView
