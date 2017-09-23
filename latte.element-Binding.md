## Property Binding
Property binding brings a pointer to the element where the property is located.
```html
<div data-class="MyViewBase">
  <div data-property="myDiv">Some Text</div>
</div>
```
```typescript
class MyView extends MyViewBase{
 
  constructor(){
   super();
   this.myDiv.text = "Hello!"; // myDiv points to a Element<HTMLDiv> object
  }

}
```

## Event Binding
Binds specific events with the element. Use a colon to separate event type with handler name in class.
```html
<div data-class="MyViewBase">
  <div data-event="click:handleClick">Some Button</div>
</div>
```
```typescript
class MyView extends MyViewBase{
 
  handleClick(e: MouseEvent){
    // Do Something
  }

}
```

### Multiple events

```html
<div data-class="MyViewBase">
  <div data-event="click:handleClick;focus:handleFocus">Some Button</div>
</div>
```
```typescript
class MyView extends MyViewBase{
 
  handleClick(e: MouseEvent){
    // Do Something
  }

  handleFocus(e: Event){
    // Will be called when focus
  }

}
```

## Data Binding
```html
<div data-class="MyViewBase">
  <form>
   <input data-bind="email" placeholder="Enter your email">
   <button data-event="click:send">Send</button>
  </form>
</div>
```

### Fist Case: Property not declared

```typescript
class MyView extends MyViewBase{
 
  send(e: MouseEvent){
    // When handling the click of the button, 
    //  you may already read what user entered
    //  in the email field, because of the binding

    alert(this['email']) // Used literal because direct property not declared in TypeScript
  }

}
```

### Second Case: Property Declared

```typescript
class MyView extends MyViewBase{

  email: string;
 
  send(e: MouseEvent){
    // When handling the click of the button, 
    //  you may already read what user entered
    //  in the email field, because of the binding

    alert(this.email) // Will compile
  }

}
```

### Third Case: `onChanged` Handled

```typescript
class MyView extends MyViewBase{

  constructor(){
   super();

   // Since the emailChanged property exists, 
   //  latte will initialize the email input with
   //  the assigned value.
   this.email = "No Email";
  }
 
  send(e: MouseEvent){
    // When handling the click of the button, 
    //  you may already read what user entered
    //  in the email field, because of the binding

    alert(this.email) // Will compile
  }
  
  /**
   * Property field
   */
  private _email: string = null;

  /**
   * Gets or sets email
   *
   * @returns {string}
   */
  get email(): string{
      return this._email;
  }

  /**
   * Gets or sets email
   *
   * @param {string} value
   */
  set email(value: string){

      // Check if value changed
      let changed: boolean = value !== this._email;

      // Set value
      this._email = value;

      // Trigger changed event
      if(changed){
          this.onEmailChanged();
      }
  }

  /**
   * Back field for event
   */
  private _emailChanged: LatteEvent;

  /**
   * Gets an event raised when the value of the email property changes
   *
   * @returns {LatteEvent}
   */
  get emailChanged(): LatteEvent{
      if(!this._emailChanged){
          this._emailChanged = new LatteEvent(this);
      }
      return this._emailChanged;
  }

  /**
   * Raises the <c>email</c> event
   */
  onEmailChanged(){
      if(this._emailChanged){
          this._emailChanged.raise();
      }
  }
}
```
