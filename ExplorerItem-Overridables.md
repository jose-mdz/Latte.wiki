## Naming the Item
```typescript
    getName(): string{
      return "Item 1"
    }
```
## Assigning an Icon for the Item

    getIcon(): IconItem{
      return IconItem.fileIcon()
    }

    getIcon32(): IconItem{
      return IconItem.standard(2, 1, 32)
    }

## Loading Children
Call for loading children

    getChildrenLoader(): RemoteCall<any>{
      return House.loadPeople().withHandlers((records: Person[]) => {
           for(var i in records){
               this.children.add(new MyExplorerItem(records[i]));
           }
      });
    }
- The call should manage adding new children for the record.
- If item is never going to load any children you may set the **`loadsChildren`** flag to `false`
- If item is never going to load any children folders, you may set the **`loadsChildrenFolders`** flag to `false`
- If you modify the children of the item outside this method on other time, call `onChildrenChanged()` so the explorer may reload accordingly.

## Adding Buttons or Items for Actions

    getItems(): Item[]{
            return [
                new ButtonItem("DoSomething", null, () => {
                    alert("Done")
                })
            ]
        }
    
    getChildrenItems: Item[]{
       return [];
    }
`getChildrenItems` will place actions that apply only for child items.

## Columns for ListView
Columns must match name of fields provided by the record's `getMetadata`

    getColumns(): string[]{
      return ['name', 'age', 'height']
    }

## Customizing Columns

**Custom column width**

    getColumnWithFor(name: string): number{
      if(name == "Height"){
         return 20
      }
      return super.getColumnWithFor(name)
    }
This example only sets a different column width for the "Name" column. In other cases it calls `super` method to assign default column width.

**Custom column `Item`**

    getItemForColumn(name: string): Item{
      if(name == 'id'){
        return new ButtonItem("Delete")
      }else{
        return super.getItemForColumn(name)
      }
    }
This example creates a button item instead a typical label for the column.

## Item Deletion
Boolean indicating if item is allowed to be deleted. Default value is **false**

    getCanBeDeleted(): boolean{
      return false;
    }

## Showing a Detail View
You may return a view who handles detail of the item when selected.

    getDetailView(): View{
      return new PersonView(this.person);
    }

## Modifying the TreeItem and ListViewItem
The item automatically creates this items to represent them in the explorer, though you can change them in order to add further customization

    createTreeItem(): TreeItem{
      var item = super.createTreeItem()
      item.css('background', 'red')
    }

    createListViewItem(): ListViewItem{
      var item = super.createListViewItem()
      item.css('background', 'red')
    }
