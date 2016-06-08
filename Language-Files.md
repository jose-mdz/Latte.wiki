Latte supports natively use of multiple languages. **Even if you are publishing your app in only one language**, it's *highly recommended* to use this way of coding because it makes the code cleaner and more maintainable.

#Language Files
Language files belong in the `module/lang/` folder of your module. It contains the strings of your app in each language. For example, an app with English, French and Spanish translations would look like this:
```
📂 module/
      📂 lang/
           📄 fr.txt
           📄 en.txt
           📄 es.txt  
```

#Language Strings
Language strings are *one line of text* that represents a string of a specific language. Lines are composed of one string key followed by a blank space and then the contents of the string.
- `stringKey String Value`

According to the example, the contents of the files would be like this:

Contents of `lang/en.txt`
```
appName Calendar
ok OK
cancel Cancel
```

Contents of `lang/es.txt`
```
appName Calendario
ok Aceptar
cancel Cancelar
```

Contents of `lang/fr.txt`
```
appName Calendrier
ok Accepter
cancel Annuler
```
The rules for naming stringKeys are the same that goes for variables on JavaScript, since they are represented as variables inside code.

#Loading Modules With Language
When loading modules at PHP level, you may specify the language you want to load the module with.

For example:
```php
//Load the latte.ui module in spanish
LatteModule::memoryLoad('latte.ui', 'es');

// or

// Load app in french
LatteModule::loadMain('app', 'fr');
```

#Strings on TypeScript
The *xlatte* script will identify this strings and declare the string keys in a **global variable** called `strings`, wich contains a variable for each string key on the *language files*.
```typescript
// Log name of app
log(strings.appName)
```

String contents may have an `%s` symbol to replace it by a value. For example:
```
appName Calendar
ok OK
cancel Cancel
helloS Hello %s!
```

You can use the `sprintf` function built in the `latte` core module:
```typescript
// Say hello to John
log(sprintf(strings.helloS, 'John'))

// Will log: 
// Hello John!
```

#Strings on PHP
In PHP, a global variable called `$strings` is declared by `latte` initialization, which is an array with all the strings of the language file.

```php
// Name of app
echo $strings['appName'];
```

String contents may have an `%s` symbol to replace it by a value. For example:
```
appName Calendar
ok OK
cancel Cancel
helloS Hello %s!
```

You can use the `sprintf` function built in the `latte` core module:
```php
// Say hello to John
echo sprintf($strings['helloS'], "John");

// Will echo: 
// Hello John!
```

#String Collision
String keys can't be repeated along modules. When you compile a module and it contains a repeated string key, a compiler "Duplicate Error" will be thrown. Consider engineering your modules carefully to avoid this.