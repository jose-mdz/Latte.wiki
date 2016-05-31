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

**Example 1**:
```php

class Person extends personBase{
  
   // Deny Deletion
   public function canDelete(){ return false; }

}

// Bring person with id 1981
$p = Person::byAuto(1981);

// Delete person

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
|Code|`DL::$gobalInsert`|`Record->canInsert`
||false|false|false
||true|false|true
||false|true|true
||true|true|true

#Last Filter For

#Protecting the Database Connection Settings