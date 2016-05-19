## Naming the Item

    getName(): string{
      return "Item 1"
    }

## Assigning an Icon for the Item

    getIcon(): IconItem{
      return IconItem.standard(2, 1)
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
The call should manage adding new children for the record.

## Adding Buttons or Items for Actions

    getItems(): Item{
      return [
        new ButtonItem("Do Something", null, () => {
           alert("Doing Something!")
        });
      ];
    }


## Columns for ListView

    getColumns(): string[]{
      return ["Name", "Age", "Height"]
    }

## Columns With Custom Width

    getColumnWithFor(name: string): number{
      if(name == "Height"){
         return 20
      }
      return super.getColumnWithFor(name)
    }
This example only sets a different column width for the "Name" column. In other cases it calls `super` method to assign default column width.

## Item Deletion
Boolean indicating if item is allowed to be deleted. Default value is **false**

    getCanBeDeleted(): boolean{
      return false;
    }
