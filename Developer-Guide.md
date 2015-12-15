1. [Packages](https://github.com/textbookmania/SkyBlue/wiki/Developer-Guide#packages)  
2. [Seeds](https://github.com/textbookmania/SkyBlue/wiki/Developer-Guide#seeds) 
3. [Template Applications](https://github.com/textbookmania/SkyBlue/wiki/Developer-Guide#template-applications) 
4. [Collections](https://github.com/textbookmania/SkyBlue/wiki/Developer-Guide#collections) 
5. [Creating Forms](https://github.com/textbookmania/SkyBlue/wiki/Developer-Guide#creating-forms) 
6. [Deleting an Offer](https://github.com/textbookmania/SkyBlue/wiki/Developer-Guide#deleting-an-offer) 
7. [Matching an Offer](https://github.com/textbookmania/SkyBlue/wiki/Developer-Guide#matching-an-offer) 

##Packages
Textbook Exchange has a variety of packages that makes the program what is it.  To understand the purpose of these packages, here are a list of the important ones below:  
####[**aldeed:autoform and aldeed:collection2**](http://autoform.meteor.com)  
The auto-form allows us to create forms with ease.  Textbook Exchange has four collections: Accounts, BuyOffer, SellOffer, and Textbook.  These collections can be found in **app/server/seeds/**.  Because of the amount of collections, auto-form and collection2 is needed to provide an easier coding system for the developers.

####[**iron:router**](http://iron-meteor.github.io/iron-router/)  
The use of this package makes transitioning to different pages easier.  Each template is given a link that associated with the website.  As such, users can navigate through the website by their unique URL.  You may find the directory for all routers at **app/client/lib/router/**.  In the file, you will find many Router configurations.  This is used on all collections to wait for the collection to be loaded.  If it is not configured, the page will not be loaded properly as the data is not being processed.  

####[**ian:accounts-ui-bootstrap-3 & accounts-password**](https://www.meteor.com/accounts)  
Accounts-ui and accounts-password goes hand in hand when wanting to create an accounts system for users.  This package will provide the needs for creating a user, signing up, and validation.  

####[**atoy40:accounts-cas**](https://github.com/atoy40/meteor-accounts-cas)  
This package is used as an extension to accounts-password.  Instead of signing up for an account, the user must sign in using their CAS login.  In which case, this system will be using University of Hawaii's account system.  To change it to your University's accounts system, locate the settings development file at **/config/**.  Change the baseUrl and loginUrl to the CAS URL of your choice.  

####[**alanning:roles**](https://github.com/alanning/meteor-roles)  
Along with students, our program would also like to have additional roles to the system.  In which case, the "admin" role.  Some functions should not be for everyone and therefore, the package allows us to have a separation between parties.  To add yourself to the admin role, go to **/config/** and insert your username to the admin_users and allowed_users list.  Note, this only works for UH students only.  Please change the baseUrl and loginUrl that meets your university's CAS in order to the run the program properly.  

####[**momentjs:moment**](http://momentjs.com)
A simple package used to format dates within our collections.  
[Back to top](https://github.com/textbookmania/SkyBlue/wiki/Developer-Guide)
***  
## Seeds  
Seeds are used to initialize the system with default items for getting started with.  Accounts holds the function to validate new users.  BuyOffer and SellOffer holds an array with offers created by the admins.  You may add more offers or delete the offers to your liking.  Textbook holds seeds for UH Manoa's ICS textbooks.  This can be readjusted for books required by your department.  
[Back to top](https://github.com/textbookmania/SkyBlue/wiki/Developer-Guide) 
***  
## Template Applications
All templates in our project relies on Meteor and thus relies mostly on JavaScript.  Because of the use of templates, we are able to fit many HTML templates into one page - making for a cleaner and clearer coding format.  To add a template to your page, use `{{> NAME-OF-TEMPLATE}}`.
####**CasLogin**  
This template holds the accounts login button found in the right most side of the navigation bar.  To add more options to the dropdown menu, add an `<li>` tag to the dropdown-menu class.  To link, make sure to route the template and use the function: pathFor.  In example: `{{ pathFor 'ViewYourOffers' }}`  
####**Layout: Header, Home, Footer**
Layout is used by Meteor to layout all pages of the program, thus modifications to any part of the layout will be changed for all pages.  The header holds the navigation bar for all pages.  To add more links to the header, add an `<li>` tag under `<ul class="nav navbar-nav">`.  `<ul class="nav navbar-nav navbar-right">` holds all the functions for administrators.  Therefore, it is only visible to admins and not students.  Add as much `<li>` tags as you wish!  The home page is the page that layout will use to display when you run the program and the footer page is what will be displayed after the content of your page.
####**IfLoggedIn**  
Used to authenticate users.  If a user is not logged on for pages that have the `{{#IfLoggedIn}}` script, then this page will show up and alert the user that they must log on.  
[Back to top](https://github.com/textbookmania/SkyBlue/wiki/Developer-Guide)  
***  
##Collections  
Collections can be located at **app/lib/collections/**.  This directory holds all the collections schemas and functions to be used by the website.  Currently, there are BuyOffer, SellOffer, Student, and Textbook collections.  As a guide, I will be walking through the collection, BuyOffer.
####**Expiration**
The first line holds a variable for the expiration date.  Both Buy and Sell offers have an expiration date, one day after the offer has been made.  This can be changed by incrementing or decrementing the `expirationIN` variable as you wish.  
####**Initialization**  
For ease of use, we've created a variable that holds the string of the collection's name.  This makes it not only easier to read, but also avoids creating typos.  We must also create the collection itself by writing: `BuyOffer = new Mongo.Collection(buyoffer);`  
####**Meteor Methods**
Currently, we have the following meteor methods: addBuyOffer, editBuyOffer, and deleteBuyOffer.  These functions allows us to insert, update, and delete items in the collection by the use of the package, auto-form.  addBuyOffer is a function that takes the information given by the user and checks whether it can be validated by the schema provided.  editBuyOffer takes the doc and the docID's parameter.  Because it is looking for an item in the table, it must update by its unique ID.  deleteBuyOffer will delete the specific item by its ID.  Because we are just deleting from the collection, we do not care for the doc or validation check.
####**Schema**
The schema is used to describe the keys and values of a collection.  When in conjunction with the auto-form, the schema helps to validate the input inserted by the user before an item is inserted or updated.  For BuyOffer, we have: book, offer, condition, expirationDate, and studentID.  To add more keys, use studentID as a guideline to insert.  Label is the key's name to be displayed when generating the auto-form.  The type is the type of input that the form will be looking for.  A boolean is also used to determine whether a value must be given to the key.  
[Back to top](https://github.com/textbookmania/SkyBlue/wiki/Developer-Guide)  
***
##Creating Forms
Because we use the [aldeed:autoform](http://autoform.meteor.com) package, it is very simple to add and edit items in a collection.  Since we've created the functions in the collections file, we can just call it using the script given by the package.  In addition to the auto-form template, we've created a hook for the form.  This is used to route the user to another page when they have successfully added an item to the collection.  

Here is an example by **AddBuyOffer**:  
```
{{#autoForm collection="BuyOffer" id="AddBuyOfferForm" type="method" meteormethod="addBuyOffer"}}  
{{> afQuickFields book="book" offer="offer" condition="condition" }}
    <div>
      <button type="submit" class="btn btn-primary">Submit</button>
      <button type="button" class="btn btn-primary matches">Match</button>
    </div>
{{/autoForm}}
``` 

This script will pull up the adQuickFields template created by the package.  The collection variable is given the name of the collection and an ID for when a successful insert has been made.  The type is defined as method and also specifies that we are looking for the meteor method called "addBuyOffer" that is found within the collections file.  We then generate the fields to be inserted and the buttons for submitting the files.  To generate edit forms, this follows the same course as addBuyOffer.  
[Back to top](https://github.com/textbookmania/SkyBlue/wiki/Developer-Guide)  
***
##Deleting an Offer
First and foremost, we must be able to view a table.  The generic way to find all tables is to use `return BuyOffer.find();`.  We then add the `#each NAME` script to iterate through all the instances of the collection.  As such, we are able to find the id of all items in the list.  Because of that, we can create a delete button that when clicked, will call the delete method created in the collections file.  To view an example of the the function works, take a look at the "View Your Offers" directory.  
[Back to top](https://github.com/textbookmania/SkyBlue/wiki/Developer-Guide)  
***
##Matching an Offer  
To match with an offer, you must have two collections to compare with.  For this instance, I will be walkthrough BuyOfferMatchList JS file located in **app/client/template/pages/BuyOffer**.  As for most templates, you will have helper functions and events functions.  Helper functions are functions used within the page itself.  Events are used when you want a specific user to do something.  In the helper function, we have functions that will return the matching list of buy offers, format dates, and check whether the offer is created by the user itself.  Note that we have created a global variable that will keep track and update the list as needed.  

The template's events is where the magic happens.  When a user clicks on the class "matches", which is the "Match" button of the page, it will generate the list of sell offers that match the buy offer.  There are multiple conditions that provides extended usage such that a user can match a title, a title and an offer, a title and its condition, or all of the above.  Once it finds the exact values of the query given, it will append it to the BuyOfferMatchList variable which is then displayed through the ListBuyOfferMatches template.  
[Back to top](https://github.com/textbookmania/SkyBlue/wiki/Developer-Guide) 