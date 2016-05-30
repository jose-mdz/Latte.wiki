Latte provides a mechanism to seamlessly communicate your PHP code with your TypeScript code. The idea behind this is based on Remote Method Invocation (RMI).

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