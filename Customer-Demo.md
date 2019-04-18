# Demo of the bamazonCustomer.js file

If you have already completed all the steps in [Getting Started](https://github.com/Vincent440/bamazon/wiki/Getting-Started).

Then you are ready to begin, This file has samples screenshots from the bamazonCustomer.js file to display how each step of the application will work once you have the functioning app set up.
 
---

To execute the file you have to input:

`node bamazoncustomer.js`
In the CLI/Terminal.

1. Upon loading the application the user will see a table containing:
   * ID
   * Item Name
   * Price

* After you have started the application you should see a screen similar to this:
![Image of customer inventory view on file load](https://github.com/Vincent440/bamazon/blob/master/images/cus/cusdisplay.png)

1. Prompts For the user to enter a Item ID
   * The ID entered must a _whole number & **Valid** item-ID_
   * A Valid ID would only be an item ID that was displayed to the user from the table showing all items currently IN-Stock in the database.
![Image of ITEM ID validation](https://github.com/Vincent440/bamazon/blob/master/images/cus/idvalid.png)


1. Prompts for the Amount of that Item they would like to buy
   * This must be a valid whole number input, greater then 0.
![Image of Item amount validation](https://github.com/Vincent440/bamazon/blob/master/images/cus/amountval.png)

1. Once the User has entered an ID , and an Order Amount:
   * __IF Amount is in-stock:__ 
      * Then the order is placed and the total cost of the order is displayed in a table with order information. An inquirer confirm prompt is then displayed to the user:
![Image of Successful order completed table](https://github.com/Vincent440/bamazon/blob/master/images/cus/cusvalidorder.png)
         * Would you like to make another purchase?
            * YES displays the updated inventory & prompts user to enter ID + Amount to make another purchase.

![Image of Updated inventory after purchase](https://github.com/Vincent440/bamazon/blob/master/images/cus/updatedstock.png)
            * NO exits the application. 
![Image of Selecting NO to Exit App](https://github.com/Vincent440/bamazon/blob/master/images/cus/exitapp.png)
   * __IF amount is NOT in-stock:__

        * The Order is blocked 
        * The attempted order information is displayed
![Unsuccessful order Image, Displaying table](https://github.com/Vincent440/bamazon/blob/master/images/cus/cusfailed.png)
        * The Current inventory is redisplayed and the user is prompted to again to enter item ID and amount to place new order

---
[Wiki Home Page](https://github.com/Vincent440/bamazon/wiki) | [Bamazon Readme](https://github.com/Vincent440/bamazon/blob/master/README.md) |[Manager Demo](https://github.com/Vincent440/bamazon/wiki/Manager-Demo)