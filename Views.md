Views are fragments of UI that contains other views, along with gizmos that make them useful for specific things.

## View Life Cycle
Views may contain other views through its `container` property.

```typescript
// Assuming there is a *currentView*
parentView.view = newView;
```
In the last example, calls should occur in the following order:

|   |Parent View     |Current View|New View    |
|---|----------------|------------|------------|
| 1 |                |`onUnload()`|            |  
| 2 |                |            |`onLoad()`  |  
| 3 |Appends New View|            |            |
| 4 |                |            |`onLayout()`|  
| 5 |Shows New View  |            |            |
| 6 |                |            |`onShown()` |
| 7 |Hides Current   |            |            |
| 8 |                |`onHidden()`|            |

## Changes & Saving
Views can be aware of **unsaved changes**. By affecting the `unsavedChanges` property, the view will know that something is pendent to save.

```typescript
class MyView extends View{

  /*
   * Override this to save the changes of the view.
   * You must set unsavedChanges property to false manually.
   */
  onSaveChanges(){
      myDataObject.save(() => this.unsavedChanges = false)
  }

}
```

#### The `View` Class Implements `ISaveContainer`
In order for the `View` object to keep track of the changes that happen inside of it. For example:
```typescript
class MyView extends ColumnView{

  f: FormItem

  constructor(){
    f = new FormItem()

    // Add the Form to the save items
    //  so the view can be aware of changes 
    //  made to its input items.
    this.saveItems.add(f)
  }  

}
```

## DialogView
Dialog view is used to present dialogs to the user.
### `DialogView.input()`
This method is a very powerful yet practical way to ask the user for input data in a dialog.
Presents inputs to the user. You can quickly set up the dialog by specifying:

- Title for dialog
- `IInput` fields
- Validation logic (optional)
- Save logic

```typescript
DialogView.input("Change Password",
 {
   password: {
     text: "Choose a Password",
     type: 'password'
   },
   confirm: {
     text: "Confirm Password",
     type: 'password'
   }
 },
 // Validation logic
 (values, inputs){
    // Password should be longer than 5 chars
    inputs['password'].valid = values['password'].length >= 5

    // Passwords should match
    inputs['confirm'].valid = values['password'] == values['confirm']
 },
 // Save
 (values) => {
    this.savePassword(values['password'])
 }
);
```
#### Validation
The validation callback passes two arguments:
- `values` An object with the values of the inputs
- `inputs` An object with the `InputItem` objects of the inputs

You should take advantage of these two objects to check for the validity of the entered data by the user.

The validation result is processed as follows:
- If result of validation is a `boolean`, this will be taken as validation process.
- If no result of validation, the `isValid` flag of the form will be checked.
- If result is a `callback`, then the process will be repeated after executing the callback.

#### Validating the Form Through a Callback
When validating, instead of returning a boolean you may return a callback to indicate further operations need to be performed to validate the form. Then the execution will proceed to call the `save` callback.

For example, imagine for the password dialog, that when validating you need to get to the server to check if the `current` password is valid. In this case the return of the validation callback should be another callback.
```typescript
 // Validate
 (values, inputs){

    // Instead of returning a boolean, return a callback
    return (callback) => {

      // Go to the server to check if password is valid
      user.checkPasswordIsValid(values['current'].send((wasValid: boolean) => {

        // Affect the valid flag of the input to reflect state of data
        inputs['current'].valid = wasValid

        // Execute callback to inform validation has ended
        callback();
      })
    }
 }
```
In this example, the code in the `Dialog.input` method will automatically call the handler, disable the dialog while the callback is being executed, and enable the dialog once the callback has completed. The treatment given to the result works just as originally intended, you may return a `boolean` to indicate validation success, or return nothing to let the form's `isValid` flag determine the valid state of the data.

## TabView
Basic usage of a TabView
```typescript
/*
 * Basic implementation of a TabView
 */
export class MyTabView extends TabView{

  tabDetail: TabItem
  tabOther: TabItem

  detailView: View
  otherView: View

  constructor(){

     // Initialize Views
     this.detailView = new View()
     this.otherView = new View() 

     // Initialize and add tabs
     this.tabs.addArray([
       this.tabDetail = new TabItem("Detail"),
       this.tabDetail = new TabItem("Other")
     ])

     // Select default tab
     this.selectedTab = this.tabDetail;
  }

  /*
   * Override. Handle tab change.
   */
  onSelectedTabChanged(){
    super.onSelectedTabChanged();

    if (this.selectedTab == this.tabDetail){
       this.view = this.detailView;

    }else if (this.selectedTab == this.tabProps){
       this.view = this.propsView;
    }
  }

}
```