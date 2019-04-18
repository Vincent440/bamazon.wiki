# Getting Started with the Bamazon Application

There are a few steps involved with using this application. 

Things you are going to need to have previous experience with:
* VSC/An IDE or a text editor - to view/modify the code to add your database password into the files.
* Node.js - to run the server and take in user input to make database queries 
* MySQL workbench - to create the SQL database
* Terminal/Cli - to run the app.

1. Clone or Fork the github repository for this application here. [Bamazon Repository Page](https://github.com/Vincent440/bamazon) using your command line.
```
https://github.com/Vincent440/bamazon.git
```

1. Open up MySQL workbench
   * Connect to the server
   * Run the schema.sql file to create the database
   * then run the seeds.sql file to insert mock data into the products table of the database. 

1. Once you have the files installed locally you will need to update your password in the files as well as verify the database settings are set up according to your local configuration. Verify these settings are correct before moving onto the next step.
   * host
   * port
   * user
   * password
   * database

![customer connection code](https://github.com/Vincent440/bamazon/blob/master/images/connectformat.png)

1. Open up the command line interface and run NPM install to download the required node package manager files the application requires.
```
npm install
```

1. After you have the Bamazon database set up your password to the database password in the JavaScript files, and the required NPM packages installed you are ready to execute the application. 

---
[ Wiki Home Page ](https://github.com/Vincent440/bamazon/wiki) | [ Customer File Demo ](https://github.com/Vincent440/bamazon/wiki/Customer-Demo)  | [ Manager Demo ](https://github.com/Vincent440/bamazon/wiki/Manager-Demo) | [ README ](https://github.com/Vincent440/bamazon/blob/master/README.md)