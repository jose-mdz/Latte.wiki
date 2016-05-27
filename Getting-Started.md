Lets get started with a first project in Latte. At first, it may seem like a little work to get started with a project, but once you did it, you will be able to set up a new project in seconds.

#Technologies
You should be familiar with the following technologies:
- Web Servers ([XAMPP](https://www.apachefriends.org/) will do just fine)
- [Node.js](https://nodejs.org)
- [TypeScript](http://typescriptlang.org)
- [PHP](http://php.net)
- [MySQL](http://mysql.org)
- HTML5 / CSS3

#Setting up the Environment
Make Sure you have this things installed on your machine
- Web Server (running [PHP](http://php.net))
- [MySQL](http://mysql.org/download)
- [node.js](https://nodejs.org) (basics)
- Modules of [NPM](https://www.npmjs.com/)
  - [typescript](https://www.npmjs.com/package/typescript)
  - [mysql](https://www.npmjs.com/package/mysql)
  - [xlatte](https://www.npmjs.com/package/xlatte)

#Hello World!
Of course the first project it's going to be a *Hello World* project.
- Download a copy of [Latte](http://github.com/menendezpoo/Latte)
- Rename directory from `Latte` to `HelloWorld`
- Set up a site in your local web server to `HelloWorld/html` with name `http://hello.local`
- Edit the file: `HelloWorld/latte/app/ts/Main.ts` and let it like this:
```typescript
module latte {

    /**
     * Main Class
     * Your app starts here.
     */
    export class Main {

        /**
         * Start your program on the constructor.
         */
        constructor() {
            log("Hello World")
        }

    }

}
```
- Time to compile. Open a terminal, go to the directory `HelloWorld`
- Enter `xlatte app`
- If compilation is successful you should see no message.
- Go to your browser and type `http://hello.local`
- Open the console of your browser.
- Be amazed by the console message `Hello World`

Now, there's a lot going on on this first Hello World project.

- Module Architecture
- Remote Calling
- latte.data Guide
- latte.ui Guide
- latte.element Guide



