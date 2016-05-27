Latte supports natively use of multiple languages. Even if you are publishing your app **in only one language, it's always recommended** to use this way of coding because it makes the code cleaner and more maintainable.

#Language Files
Language files belong in the `module/lang/` folder of your module. It contains the strings of your app in each language. For example, an app with English, French and Spanish translations would look like this:
```
📁 module/
      📁 lang/
           📄 fr.txt
           📄 en.txt
           📄 es.txt  
```
Language strings are files with `txt` extension with the format:
- `stringKey String Value`

This is a string key followed by a blank space and then the contents of the string. The rules for naming stringKeys are the same that goes for variables on JavaScript, since they are represented as variables inside code. String contents may have an `%s` symbol to replace it by a value. For example:

Contents of `lang/en.txt`:
```
appName My App
helloS Hello %s!
```
The xlatte script will identify this strings and declare global objects that will let you call the strings from code, both TypeScript and PHP.

When in TypeScript code, you may reference the string as:
```typescript
log(sprintf(strings.helloS, 'John'))
```