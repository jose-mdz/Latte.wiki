- [Name & Icon of the Item](https://github.com/menendezpoo/Latte/wiki/ExplorerItem-Overridables#name--icon-of-the-item)
- [Loading Children](https://github.com/menendezpoo/Latte/wiki/ExplorerItem-Overridables#loading-children)
- [Adding Buttons or Items for Actions](https://github.com/menendezpoo/Latte/wiki/ExplorerItem-Overridables#adding-buttons-or-items-for-actions)
- [Columns for ListView](https://github.com/menendezpoo/Latte/wiki/ExplorerItem-Overridables#columns-for-listview)
- [Customizing Columns](https://github.com/menendezpoo/Latte/wiki/ExplorerItem-Overridables#customizing-columns)
- [Item Deletion](https://github.com/menendezpoo/Latte/wiki/ExplorerItem-Overridables#item-deletion)
- [Showing a Detail View](https://github.com/menendezpoo/Latte/wiki/ExplorerItem-Overridables#showing-a-detail-view)
- [Modifying the TreeItem and ListViewItem](https://github.com/menendezpoo/Latte/wiki/ExplorerItem-Overridables#modifying-the-treeitem-and-listviewitem)

## Name & Icon of the Item
```typescript
/**
 * Gets the name of the item
 * @Override
 */
getName(): string{
  return "Item 1"
}

/**
 * Gets the icon of the item
 * @Override
 */
getIcon(): IconItem{
  return IconItem.fileIcon()
}

/**
 * Not currently in use
 */
getIcon32(): IconItem{
 return IconItem.standard(2, 1, 32)
}
```
## Loading Children
Call for loading children
```typescript
/**
 * Gets the loader of children items
 * @Override
 */
getChildrenLoader(): RemoteCall<any>{
  return House.loadPeople().withHandlers((records: Person[]) => {
    this.children.addArray(
      records.map(
        (r) => new MyExplorerItem(r)
      )
    );
  });
}
```
- The call should manage adding new children for the record.
- If item is never going to load any children you may set the **`loadsChildren`** flag to `false`
- If item is never going to load any children folders, you may set the **`loadsChildrenFolders`** flag to `false`
- If you modify the children of the item outside this method on other time, call `onChildrenChanged()` so the explorer may reload accordingly.

## Adding Buttons or Items for Actions
```typescript
/**
 * Gets the items (actions) of the item
 * @Override
 */
getItems(): Item[]{
  return [
    new ButtonItem("DoSomething", null, () => {
      alert("Done")
    })
  ]
}

/**
 * Gets the items (actions) of the child items
 * @Override
 */
getChildrenItems: Item[]{
  return [];
}
```
`getChildrenItems` will place actions that apply only for child items.

## Columns for ListView
Columns must match name of fields provided by the record's `getMetadata`
```typescript
/**
 * Gets the columns of the item
 * @Override
 */
getColumns(): string[]{
  return ['name', 'age', 'height']
}
```
## Customizing Columns

**Custom column width**
```typescript
/**
 * Gets the width of columns
 * @Override
 */
getColumnWithFor(name: string): number{
  if(name == "Height"){
    return 20
  }
  return super.getColumnWithFor(name)
}
```
This example only sets a different column width for the "Name" column. In other cases it calls `super` method to assign default column width.

**Custom column `Item`**
```typescript
/**
 * Gets the items for columns. Default item is LabelItem.
 * @Override
 */
getItemForColumn(name: string): Item{
  if(name == 'id'){
    return new ButtonItem("Delete")
  }else{
    return super.getItemForColumn(name)
  }
}
```
This example creates a button item instead a typical label for the column.

## Column Headers
Column headers are provided as the parent of the items.
```typescript
   /**
     * Provides 3 column headers for children
     */
    getColumnHeaders(): ColumnHeader[]{
        return [
            new ColumnHeader(strings.title, 150),
            new ColumnHeader(strings.description),
            new ColumnHeader(strings.name)
        ];
    }
```

## Item Deletion
Boolean indicating if item is allowed to be deleted. Default value is **false**
```typescript
/**
 * Gets a value indicating if the item may be removed
 * @Override
 */
getCanBeDeleted(): boolean{
  return false;
}
```
## Adding Items to the Detail Options Button
You may add items to the detail options button
```typescript
/**
 * Gets the items of the options in detail view
 * @Override
 */
getDetailViewOptions(): Item[]{
  return [new ButtonItem("My Option")];
}
```
## Showing a custom Detail View
You may return a view who handles detail of the item when selected.
```typescript
/**
 * Gets the detail view of the item
 * @Override
 */
getDetailView(): View{
  return new PersonView(this.person);
}
```

## Showing a Custom Children View
By default, children are added in a ListView.
```typescript
/**
 * Gets the children view of the item
 * @Override
 */
getChildrenView(): View{
  return new PeopleView();
}
```


## Modifying the TreeItem and ListViewItem
The item automatically creates this items to represent them in the explorer, though you can change them in order to add further customization
```typescript
/**
 * Creates the TreeItem for this explorer item
 * @Override
 */
createTreeItem(): TreeItem{
  let item = super.createTreeItem()
  item.css('background', 'red')
}

/**
 * Creates the ListViewItem of this explorer item
 * @Override
 */
createListViewItem(): ListViewItem{
  let item = super.createListViewItem()
  item.css('background', 'red')
}
```