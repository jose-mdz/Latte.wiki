This tutorial will guide you to have a good idea how to manage data with Latte, and we are sure you will find it extremely interesting.

#Set Up Project
Following the same methodology you did in [Hello World](https://github.com/menendezpoo/Latte/wiki/Hello-World) set up a project named `Contacts` on the URL `http://contacts.local`.

#Create Contacts Database
- Go to your favorite MySQL tool and create a database named `contacts`
- Create a table named `person` with the following specification:

|Field|Type|Extra
|---|---|---
|idperson|int|auto_increment
|name|varchar(128)|
|lastname|varchar(128)|
|birth|date|
|phone|varchar(128)|
|cellphone|varchar(128)|
|email|varchar(128)|

**❗️ Dont forget to make the `idperson` field auto-incremental**

#Update `module.json`
- Go to the `/Contacts/latte/app/module.json` file
- Leave it like this:
```json
{

  "connection": {
    "host": "localhost",
    "user": "root",
    "password" : "your_password",
    "database": "contacts"
  },

  "records": [
    "Person"
  ],

  "module-include":[
    "latte.data"
  ]
}
```
**❗️ Dont forget adjust the settings on `connection` to match the connection to your database**

#Compile
- Take a look to your `app` module files. They should look like this:
```
📂 app/
   📁 ts/
        📄 Main.ts
   📄 module.json
```
- Go to your terminal and compile the module.
- If compilation is successful, when you return to your IDE you will notice that some folders were created.
```
📂 module/
   📁 php/📄 Person.php
   📁 support/
   📁 ts/ 📁 Records/📄 Person.ts
        📄 Main.ts
   📄 module.json
```
