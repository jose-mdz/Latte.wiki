## DataRecordChildrenView & DataRecordChildrenWidget
This controls are useful for showing lists of items. The constructor takes four optional arguments that allows you to specify how to load, add, edit and remove children of the record linked to the widget. `DataRecordChildrenView`shows the items in a `ListView` while `DataRecordChildrenWidget` shows them in a `Widget`.

```typescript
/*
 * Widget for showing Person Items
 */
var widget = new DataRecordChildrenWidget(
  // Load Children
  () => {
    Person.relatives().send((rs: Person) => {
      rs.forEach((r: Person) => {
        var item = new SelectableLabel()
        item.text = r.name
        item.tag = r
        widget.children.add(item)
      })
    })
  },
  
  // Child Add
  () => {
    DataRecordDialogView.editRecord(
      new Person(), 
      () => {widget.reloadChildren(), 
     "New Person"
    )
  },

  // Child Edit
  () => {
    DataRecordDialogView.editRecord(
      widget.selectedChild.tag,
      () => {widget.reloadChildren()},
      "Edit Person"
    )
  },

  // Child Remove
  () => {
    widget.selectedChild.tag.remove(() => {widget.reloadChildren()})
  }
)
```
This example creates a widget that will be able to show a person list, create new people and edit them in a `DataRecordDialogView` and also delete the records.