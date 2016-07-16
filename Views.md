Views are fragments of UI that contains other views, along with gizmos that make them useful for specific things.

#TabView
Basic usage of a TabView
```typescript
export class MyTabView extends TabView{

  tabDetail: TabItem
  tabOther: TabItem

  detailView: View
  otherView: View

  constructor(){

    this.detailView = new View()
    this.otherView = new View() 

     this.tabs.addArray([
       this.tabDetail = new TabItem("Detail")
       this.tabDetail = new TabItem("Other")
     ])

     this.selectedTab = this.tabDetail;
  }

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