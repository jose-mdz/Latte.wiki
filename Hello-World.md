Lets get started with a first project in Latte. At first, it may seem like a little work to get started with a project, but once you did it, you will be able to set up a new project in seconds.

# Hello World Step by Step
Of course the first project it's going to be a *Hello World* project.

## Prepare Project
- Download a copy of [Latte](http://github.com/menendezpoo/Latte)
- Rename directory from `Latte` to `HelloWorld`

## Edit Main.ts
- Edit the file: `HelloWorld/latte/app/ts/📄Main.ts` and let it like this:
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

## Compile `app` module
- Open a terminal, go to the directory `HelloWorld`
- Enter `xlatte app`
```
$ cd /path/HelloWorld
$ xlatte app
```
- If compilation is successful you should see no message.

## Set up http://hello.local
These instructions work on a typical XAMPP installation with Apache2 as the web server.
You may have to adapt to your own configuration of Apache or Web Server of your choice.
- Locate the path to your `📁HelloWorld` directory. Let's say its path is `path`
- Open Apache's `📄 httpd.conf`
- Add the following code at the end of the file:
```apacheconf
#
# Give permissions to directory of project
#
<Directory "path/HelloWorld/html">
    Options Indexes FollowSymLinks Includes ExecCGI
    AllowOverride All
    Require all granted
</Directory>

#
# Declare virtual host
#
<VirtualHost *:80>
    DocumentRoot path/HelloWorld/html
    ServerName hello.local
</VirtualHost>
```
> **Important**: This configuration is not always the same in all Apache2 versions.
> <br>Please refer to https://httpd.apache.org/ to have further information on this.

- Now you have to edit your hosts file, and add the `hello.local`
- Windows: `C:\Windows\System32\drivers\etc\hosts`
- Mac / Unix: `/etc/hosts` 
```
# My Hosts
127.0.0.1     hello.local
```
>**Important**: Altering your *hosts* file requires administrative privileges and do it at your own risk.

## Run
- Go to your browser and type `http://hello.local`
- Open the console of your browser.
- **Be amazed by the console message** `Hello World`

# You did it!

Setting up your first project is always the hardest part. Now, let's review a copule of things that you learnt by following this tutorial:

- Start a new latte based project.
- Declare a TypeScript class to run code.
- There is a global `log` function that pretty much does the same thing of `console.log`.
- You compiled a module named app.
- You configured a virtual server (if using Apache) to host it in your machine.

