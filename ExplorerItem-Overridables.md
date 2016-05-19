## Item Deletion
Boolean indicating if item is allowed to be deleted. Default value is **false**

    getCanBeDeleted(): boolean{
      return false;
    }

## Loading Children
Call for loading children

    getChildrenLoader(): RemoteCall<any>{
      return House.loadPeople().withHandlers((people: Person[]) => {
           for(var i in people){
               this.children.add(new ExplorerPerson(people[i]));
           }
      });
    }


- `getItems(): Item[]`
  <br>Items to show on the toolbar for actions
- getName(): string
- getIcon(): IconItem
- getColumns(): string[]
- getColumnWithFor(name: string): number