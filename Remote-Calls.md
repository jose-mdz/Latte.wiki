Latte provides a mechanism to seamlessly communicate your PHP code with your TypeScript code. The idea behind this is based on Remote Method Invocation (RMI).

# PHP: Server Side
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

## The Correct Parameters

## Paginated Results

## Throw Exceptions for Failure
# TypeScript: Client Side
## Sending Messages
## Message Class
## RemoteCall Class
## When Things Go Wrong
###Network Availability
###PHP Errors
###Empty Response