## Event Binding
```html
<div data-class="MyViewBase">
  <div data-event="click:handleClick">Some Button</div>
</div>
```
```typescript
class MyView extends MyViewBase{
 
  handleClick(e: MouseEvent){
    // Do Something
  }

}
```