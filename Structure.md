# Website Structure

GF3's `/app` directory is where most changes will occur.

## `application` folder

This is where GF3 stores some key global resources to function, such as FatFreeFramework and GrumpyPDO. This is also where the routes.ini file is located which tells the server how to handle requests.

This folder is where I would put other global function files like utility classes, then `require` them in `index.php` to allow any page to access them.

## `modules` folder

A very important folder, used to store all of the different modules used in your website. A module can consist of any building blocks of your website, such as an `auth` module for example, which could handle logging in and registering users, and handle permission checks, or even a simple web page with some text on it.

## `templates` folder

Stores all of the templates used around your site. A template is essentially a shell of a webpage which is used to show module content.
Some common uses are a main template which can contain your websites menu bars and such so you don't have to define them for every module.

These template files allow you to use F3 Template Language to access variables from PHP, such as what module is currently loaded, which can be used to automate menu bars active attributes.

