Views are fragments of UI that contains other views, along with gizmos that make them useful for specific things.

##View Life Cycle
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

##DialogView
Dialog view is used to present dialogs to the user.
###`DialogView.input()`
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
    inputs['password'].valid = values['password'].length >= 5;

    // Passwords should match
    inputs['confirm'].valid = values['password'] == values['confirm'];
 }
 // Save
```

####Validating the form

##TabView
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