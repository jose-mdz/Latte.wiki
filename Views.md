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
| 0 |Appends New View|            |            |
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