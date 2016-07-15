Views are fragments of UI that contains other views, along with gizmos that make them useful for specific things.

#TabView
Basic usage of a TabView
```typescript
export class MyTabView extends TabView{

  constructor(){
     this.tabs.addArray([
       this.tabDetail
       this.tabProps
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

  private _tabDetail: TabItem

  get tabDetail(): TabItem{
    if (!this._tabDetail)
      this._tabDetail = new TabItem("Detail")

    return this._tabDetail
  }

  private _tabProps: TabItem

  get tabProps(): TabItem{
    if (!this._tabProps)
      this._tabProps = new TabItem("Properties")

    return this._tabProps
  }
}
```