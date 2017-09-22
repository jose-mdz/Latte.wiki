The following fields can be used to mark metadata on records specification

- **category**: Specifies a category of the field
- **defaultValue**: Specifies a default value
- **hint**: Gives a hint about the value
- **loaderFunction**:Function Method to use as loader of suggestions, when `type` set to `record`
- **options**:(Array|Object) Options to display if `type` set to `combo`. If Object, keys will be used as values
- **readonly**:boolean Flag to indicate if field should be read-only. 
- **recordType**:string Name of the class of the record, when `type` set to `record`
- **separator**:bool Flag to indicate a separator is needed after the input
- **text**:string Text to show on field
- **type**:string Any of the values:
  * `string`
  * `text`
  * `html`
  * `number`
  * `integer`
  * `float`
  * `boolean`
  * `switch` (iOS Style)
  * `password`
  * `date`
  * `time`
  * `datetime`
  * `enumeration`
  * `combo`
  * `radio`
  * `flags`
  * `file`
  * `image`
  * `custom`
  * `record`
  * `record-combo`
- **visible**:boolean | `if-inserted` | `if-not-inserted` | `if-value` Indicates if field should be visible on UI

Example:
```typescript
getMetadata(): any{
  return {

    fields:{
      started: {
        text: strings.started,
        type: 'datetime',
        visible: false,
        readonly: true
      },
      ended: {
        text: strings.ended,
        type: 'datetime',
        visible: false,
        readonly: true
      }
    }
  }
}
```

## Implementing a Record Field
Specify the type of field and `loaderFunction`
```typescript
iduser: {
  text: strings.user,
  type: 'record',
  recordType: 'User',
  loaderFunction: User.suggestionLoader()
}
```
Implement loader function:
```typescript
/**
 * Gets the suggestion loader
 * @returns {*}
 */
static suggestionLoader(){

  // Return the loader function
  return (d: DataRecordValueItem, callback: (items: Item[]) => any): Message  => {

    // Return search Message
    return User.search(d.text).send((records: User[]) => {

      // Items to return on callback
      let items: Item[] = [];

      // Add a button for each result hit
      records.forEach((r: User) => {
          items.push(new ButtonItem(r.name, null, () => d.record = r));
      });

      // Callback to inform load completion
      callback.call(this, items)

     })
  }
}

/**
 * Shorter version
 * Gets the suggestion loader
 * @returns {*}
 */
static suggestionLoader(){

  // Return the loader function
  return (d: DataRecordValueItem, callback: (items: Item[]) => any): Message  => {

    // Return search Message
    return User.search(d.text).send((records: User[]) => {

      // Callback to inform load completion
      callback.call(this,
        records.map( (r) =>
          new ButtonItem(r.name, null, () => d.record = r)
        )
      );

     })
  }
}
```
The suggestion loader is a function who receives the following arguments:
- `DataRecordValue` The item issuing the request
- `(items: Array<Item>) => any)` The callback to call when suggestions are ready
- It must return a `Message` object to issue the request when necessary

The server side search method should look like something like this:
```php
    /**
     * @remote
     * @param string $name
     * @return User[]
     */
    public static function search($name){
        return DL::arrayOf('User', "
            SELECT #COLUMNS
            FROM user
            WHERE name LIKE '$name%'
        ");
    }
```

## Form Creation
You can manipulate the automatic creation of the record's form by declaring one of this two methods:
- `onFormCreating(form: DataRecordFormItem)` Occurs before filling form items
- `onFormCreated(form: DataRecordFormItem)` Occurs after filling form items

Example:
```typescript
onFormCreated(form: DataRecordFormItem){

  // Change color of iduser
  form.byName('iduser').style.css('background', 'red');

}
```

## String Representation of a Field
You may declare a property with the suffix `String` in order to retrieve a formatted value of the record when creating the form
```typescript
/**
* Gets the formatted price
*
* @returns {string}
*/
get priceString():string {
   return Culture.formatCurrency(this.price);
}
```