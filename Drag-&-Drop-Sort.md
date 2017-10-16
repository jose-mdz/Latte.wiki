# Implementing Drag & Drop Sort on an Item

It's common to desire Drag & Drop style for reordering items in a container. Follow this steps:

- Initialize draggable items
- Handle `MouseMove` on container
- Implement a `itemAt` method
- Handle `itemDrop`
- Correct Items `Collection` if necessary

## Initialize Draggable Items
```typescript
/**
 * Spacer marks the place where item would end up
 */
private _spacer: DivElement;

/**
 * Handle Item Adding.
 **/
onAddItem(item: Item){
    super.onAddItem(item);

    item.dragSource = item.element;
    item.hideWhileDragging = true;

    item.beingDraggedChanged.add(() => this.handleBeingDragged(item));
    item.dropped.add(() => this.handleDrop(item));
}

/**
 * Handles an item being dragged
 * @param item
 */
private handleBeingDragged(item){

    if(!item.beingDragged) {
        return;
    }

    let itemBounds = Rectangle.fromElement(item.raw);

    this._spacer = new DivElement('drag-drop-spacer');
    this._spacer.style.width = itemBounds.width + 'px';
    this._spacer.style.height = itemBounds.height + 'px';

    // Insert next to dragging element
    item.element.after(this._spacer.element);
}
```

## Handle `MouseMove` on container
```typescript
/**
 * Initializer
 */
constructor() {
    super();

    this.raw.addEventListener('mousemove', e => this.mouseMove(e));
}

/**
 *
 * @param {MouseEvent} e
 */
mouseMove(e: MouseEvent){

    // Check for drag
    if(!(UiElement.dragging && UiElement.draggingElement instanceof Item)) {
        return;
    }

    // Bounds to check sides
    let b = Rectangle.fromElement(this.raw);
    let hit = this.itemAt(e.clientX, e.clientY);

    if(hit) {

        // Insert spacer before or after hit item
        if(e.clientY > b.center.y){
            hit.element.after(this._spacer.element);
        }else{
            hit.element.before(this._spacer.element);
        }
    }
}
```

## Implement a `itemAt` method
```typescript
/**
 * Searches for the item at the specified coordinate
 * @param {number} x
 * @param {number} y
 * @returns {latte.Item}
 */
private itemAt(x: number, y: number): Item{
    for(let i = 0; i < this.items.length; i++){
        let item = this.items[i];
        let b = Rectangle.fromElement(item.raw);
        if(b.contains(x, y)) {
            return item;
        }
    }
    return null;
}
```

## Handle `itemDrop`
```typescript


/**
 * Handles drop of item
 * @param {latte.Item} item
 */
private handleDrop(item: Item){

    // Move card in DOM
    item.element.insertAfter(this._spacer.element);

    // Remove spacer
    this._spacer.removeFromParent();
    this._spacer = null;

    // Correct collection
    this.correctCollection();

    // Detonate event
    this.onSorted();

}
```