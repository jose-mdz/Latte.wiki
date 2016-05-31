Latte provides a mechanism to seamlessly communicate your PHP code with your TypeScript code. The idea behind this is based on Remote Method Invocation (RMI).

You used Latte's Remote Call technology on the [Hello Data](https://github.com/menendezpoo/Latte/wiki/Hello-Data) tutorial.

This means that some *methods* on your PHP code may be called directly from the client using JavaScript. Even by other kind of client, as long as an interface is developed in order to to so. It's designed to behave like fully capable REST service provider.

# PHP: Server Side
The server of your app is usually mainly just a bridge between your client and the database. In latte you can use this layer to further apply advanced business logic and deploy in seconds.

## Marking Methods as `@remote`
The way you let know Latte that a method can be called by the client is by making the `@remote` mark on the documentation section of the method. Just before the body of the method.

```php
class Home{

  /*
   * This method is marked as *remote* and can be called by the client.
   * @remote
   */
  public static function getNumber(){
    return 4110;
  }

}
```

## Only Multiline Comments
You can only use multiline (`/**/`) style comments to documentate PHP methods. Single line or other kind of commens won't be identified by Latte.
```php
class Home{

  //
  // This comment is NOT ACCEPTED and won't be recognized by xlatte
  // @remote
  //
  public static function getNumber(){
    return 4110;
  }

}
```

## Static vs Instance
Methods of classes may be static and instance methods. As you can see the example above, `getNumber` was declared static. 

This is because if you want to call an *instance method* you should indicate how to **bring this instance to life**, and then call the method on it.

Thus, the following rules apply.
- Any class of any kind in PHP may declare **static** `@remote` methods.
- Only classes extending `DataRecord` may declare **non static** `@remote` methods.

## Arguments and Return Value
- It's important to know that **every argument must be documented** or else the compilation process **will fail**.
- Although data types between PHP and JavaScript are alike, not everything can be passed as arguments for `@remote` methods.

The format of the PHPDoc must be `@param type $argumentName`, example:
```php
class Home{

  /*
   * This comment
   * @remote
   * @param string $name
   * @return boolean
   */
  public static function isMember($name){
    return $name == 'Joseph';
  }

}
```

### Accepted Arguments
These are the only types of arguments accepted:

|PHP Type| Converted to TypeScript Type
|---|---
|bool|boolean
|boolean|boolean
|string|string
|int|number
|float|number
|double|number
|mixed|any
|*|any
|object|any

###Returning Values
The same values can be returned, additionally:

|PHP Type| Converted to TypeScript Type
|---|---
|DataRecord|DataRecord
|[Subclass of DataRecord]|[Subclass of DataRecord]
|(array)|(array)

Example of returning array:
```php
class Home{

  /*
   * The return of method may be an array
   * @remote
   * @return string[]
   */
  public static function members(){
    return array("Joseph", "Paul");
  }

}
```

### Paginated Results
TypeScript counts with an `inteface` for handling paginated results, called `PageResult`. Is generic and takes the type of the records they return.
```php
class Home{

  /*
   * Returns a page of people
   * @remote
   * @return PageResult<Person>
   */
  public static function members($page){
    return DL::pageOf('Person', "SELECT * FROM person", $page);
  }

}
```

## Throw Exceptions for Failure
When something goes wrong, you may throw an Exception to indicate failure of execution. This Exception will be handled properly by Latte and return the message as failed to the client.

```php
class Home{

  /*
   * This comment
   * @remote
   * @param string $name
   * @return boolean
   * @throw Exception
   */
  public static function isMember($name){
    
    if(!Session::hasSession){
      throw new Exception("There is no Session");
    }

    return $name == 'Joseph';
  }

}
```
The script throws an exception if no session is detected. Control flow is easier to handle and follow.

# TypeScript: Client Side
Sending remote calls to server is an everyday thing in Latte. From the Latte perspective, the client's browser is just another client from which calls can be made. We advise you to rely on PHP Session mechanism to keep track of the client activity and know if the correct user is making the calls.

## Sending Messages
Since the TypeScript side of the classes mimic the names of the methods, things get really easy:
```typescript
// Call the method we declared on PHP
Home.isMember('Joe').send((result: boolean) => {
  log(result)
})
```

- The class Home is available in TypeScript since it has `@remote` methods.
- The method `isMember` is callable because it is marked as `@remote`.
- Calling the method `isMember` return a `Message` object.
- Calling the `send` method of `Message` actually sends the message.
- The callback of the `send` method brings the processed result, if success on call.

## RemoteCall Class
This class represents the call to a single method of a class of a module in your app.

`RemoteCall` properties:

|Property|Type|Description
|---|---|---
|moduleName|string|Name of the module of Class
|className|string|Name of Class where method is
|method|string|Name of method
|params|object|Arguments to pass to method
|id|number|Id of object (If method is instance method)

###RemoteCall<T> is Generic
The type argument of this generic class declares what kind of data the remote method returns, so if a method returns a `boolean` object, the TypeScript compiler will properly validate the kind of callback you are handling.

###Handling Responses
`RemoteCall` declares two events of type [LatteEvent](https://github.com/menendezpoo/Latte/wiki/TypeScript:-LatteEvent): 
- `success`. Occurs when call returns a result successfully.
- `failure`. Occurs when something went wrong.

All the methods generated automatically when compiling your module return a `RemoteCall` object. It is usually handled in two ways.

####Directly Sending a `RemoteCall`
To directly send the remote call, use the `send` function. This function receives two optional arguments: `success` and `failure` wich are callbacks for both scenarios.
```typescript
// Directly send a single RemoteCall
Home.isMember('Joe').send(
  // Success handler
  (b: boolean) => { log("Success") },

  // Failure handler
  () => { log("Failure") }
)
```
The `send` method wraps the call in a Message object and sends it away.

####Assigning Handlers to a `RemoteCall`
You can go line by line assigning handlers to the call:
```typescript
var call = Home.isMember('Joe')

// Assign success handler
call.success.add((b: boolean) => { log("Success") })

// Assign failure handler
call.failure.add(() => { log("Failure") })
```
Or you can use the chainable method `withHandlers`
```typescript
var call:RemoteCall<boolean> = Home.isMember('Joe').withHandlers(
  // Success handler
  (b: boolean) => { log("Success") },

  // Failure handler
  () => { log("Failure") }
)
```

## Message Class
The message class is in charge of sending `RemoteCall` objects to the server, and receiving `RemoteResponse` objects. This all can be seamless to you.

You usually use the `Message` class when you want to **send several `RemoteCall` objects at once**. To achieve this you may use the `sendCalls` static method of the class, who takes an array of `RemoteCall` objects as an argument:

```typescript
/// Send multiple calls at the same time to the server
Message.sendCalls([

  // Call to check for Joe
  Home.isMember('Joe').withHandlers( (r) => { log(r) }  ),

  // Call to check for Paul
  Home.isMember('Paul').withHandlers( (r) => { log(r) } )

])
```

In this example, the Message carried both calls and execute them in the server, making only one full trip to the server.

## When Things Go Wrong
Unfortunately not everything always work as expected. Here are a few tips and tools to handle errors.

###Network Availability
When Latte detects that the message wasn't able to be delivered to the server, it sets to `false` a flag in the `Message` object named `networkAvailable`.

```typescript
// Directly send a single RemoteCall
Home.isMember('Joe').send(
  // Success handler
  (b: boolean) => { log("Success") },

  // Failure handler
  () => { 
     if(!Message.networkAvailable){
        log("Can't reach the server")
     }
  }
)
```
###Debugging PHP From JavaScript Console
When something goes wrong in the server and the response is not in JSON format, Latte will automatically place the output of the server in the console for you to know what went wrong.

```
> Exception in class Home: Object not found in Home.php
  at line ....
  at line ....
```

###Empty Response
Sometimes when the PHP configuration doesn't allow verbosity of errors, the result page is just a blank page. For this reason, when the output of a request of a `Message` is null, latte will print the following line in the console:

```
> Empty Response.
```

###Request URL
If you are having an 404 error when sending messages, you may have to review your [configurable URLs](https://github.com/menendezpoo/Latte/wiki/Configurable-URLs)