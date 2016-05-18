The following fields can be used to mark metadata on records specification

- **loaderFunction**:Function Method to use as loader of suggestions, when `type` set to `record`
- **options**:(Array|Object) Options to display if `type` set to `combo`. If Object, keys will be used as values
- **readOnly**:boolean Flag to indicate if field should be read-only. 
- **recordType**:string Name of the class of the record, when `type` set to `record`
- **text**:string Text to show on field
- **type**:string Any of the values:
  * `string`
  * `text`
  * `html`
  * `number`
  * `integer`
  * `float`
  * `boolean`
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
- **visible**:boolean Indicates if field should be visible on UI

Example:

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