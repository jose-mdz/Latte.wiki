Security is a major concern in the design of Latte. You have to know what doors to open and which ones to close. Latte provides mechanisms for both of them.

#Global Gateways
This gateways are static properties you may set directly to the `DataLatte` (or `DL`) object. Whenever this global gateways are open, the **permission will be open**.

|Gateway|Default Value| Recommended Production Value
|---|---|---
|`globalCanDelete`|false|false
|`globalCanInsert`|true|false
|`globalCanUpdate`|true|false

```php
/// Allow Delete Gateway
DataLatte::$globalCanDelete = true;
```



#DataRecord Permissions
DataRecord.canDelete()
DataRecord.canInsert()
DataRecord.canUpdate()

#Decision Table Gateway vs DataRecord Permissions

||Gateway permission|DataRecord Permission|Operation Allowed
|---|----|----|---
|Code:|`DL::$gobalInsert`|`Record->canInsert`
||false|false|false
||true|false|true
||false|true|true
||true|true|true

**Example 1**: Record responds false to `canUpdate`:
```php
// Class declaration
class Person extends personBase{
  
   // Deny Deletion
   public function canUpdate(){ return false; }

}
```
Somewhere else in the initialization code ([_onLoad.php](https://github.com/menendezpoo/Latte/wiki/Modules#handling-module-load)):
```php

// Initialization on the code
DataLatte::$globalCanUpdate = true;

```

Somewhere in TypeScript ... `person` is a `Person` DataRecord.
```typescript
// Delete the person record
// This will be allowed!
person.remove(() => { log('Success!') })

```

#Preventors Have The Final Say
It doesn't matter what the global gateways or the DataRecord permissions say, if a preventor cancels the operation, the operation **will be cancelled**.

```php
/*
 * Cancels updating of the record
 */
public function onUpdating(){
   // There is no way to go against this cancellation
   return false;
}
```

#Protecting the Database Connection Settings
On your [module.json](https://github.com/menendezpoo/Latte/wiki/module.json-Specification) file use the `file` attribute inside the `connection` section to specify a secured file with the password of your connection.