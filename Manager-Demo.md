# Demo of the bamazonManager.js file 

If you have already completed all the steps in [Getting Started](https://github.com/Vincent440/bamazon/wiki/Getting-Started).

Then you are ready to begin, this page demonstrates below what the functioning bamazonManager.js file should look like.

---
Running the file the user will be inquirer prompted for a command input which will look similar to this:
![manager command list screen](https://github.com/Vincent440/bamazon/blob/master/images/man/managerprompt.png)

The Bamazon Managers View, allows the user to:
* "View Products for Sale" :
Selecting this command will display all of the products data from the bamazon database like below:
![Image of view all products](https://github.com/Vincent440/bamazon/blob/master/images/man/mandisplayall.png)


* "View Low Inventory":
 Display only items with a stock quantity. 
   * Prompts user to enter number amount 
![View low stock amount number input](https://github.com/Vincent440/bamazon/blob/master/images/man/lowamount.png)
   * Then Selects from the products table all item data that has a stock quantity less then the amount the user has input,Default:(100)
![Viewing low stock amount table display](https://github.com/Vincent440/bamazon/blob/master/images/man/lowinvdisplay.png)
* "Add to Inventory": ADD to the stock amount of a specific Item ID
   * Prompts user to enter a valid item ID from the products table
![Add to inventory](https://github.com/Vincent440/bamazon/blob/master/images/man/lowamount.png)
   * Prompts for a number to add to that stock quantity of that item, updates the database to increase the stock amount by that number for the item of the ID the user entered. 
![Stock successfully added to inventory](https://github.com/Vincent440/bamazon/blob/master/images/man/stockadded.png)
* "Add New Product": ADD a completely new item to the Inventory.
   * Prompts user to enter the New Product information:
      * Name
      * Department
      * Stock quantity
      * Price $
   * On successful submission then displays the new item in table format to the user:
![create new item screen](https://github.com/Vincent440/bamazon/blob/master/images/man/createnewitem.png)
   * This information is then Pushed to the products table of the Bamazon database, creating the new product information from what the user has like which can then be viewed from the inventory screen like below: 
![item created showing it in inventory screen](https://github.com/Vincent440/bamazon/blob/master/images/man/displaycreated.png)
* "EXIT": Exits the application.
   * Every command will send the user back to the menu screen, this option is available to Exit the application at anytime user is at the menu screen:
![Exit application command](https://github.com/Vincent440/bamazon/blob/master/images/man/exitapp.png)

---
[Wiki Home Page](https://github.com/Vincent440/bamazon/wiki) | [Bamazon Readme](https://github.com/Vincent440/bamazon/blob/master/README.md) |[Customer Demo](https://github.com/Vincent440/bamazon/wiki/Customer-Demo)