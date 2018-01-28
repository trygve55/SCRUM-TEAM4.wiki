* api.js:  
This sets which parts of the API will be available.
* auth.js:  
Password hashing.
* convert.js:  
Convert the currencies where needed if currency is updated somewhere.
* img_compress.js:  
Compress images so they don't take up more space than neccesary.
* main.js:  
Import modules and get the server ready to go.
* mysql.js:  
Database connection and typecasting booleans for the database.
* notify.js:  
Get things that need notifications, that appeared the last hour. (perhaps obsolete)
* sanitize.js:  
Make sure the input is not used for cross-site scripting and such.
***
## API:
* language.js:  
Allows languages to be easy to add and changed between.
* auth.js:  
Controls login and logout services, as well as facebook login.
* user.js:  
User control. Create, remove and edit users. Also makes sure that the usernames and emails are correct.
* group.js:  
The general group related functions. More specific for the various tabs is contained in shopping list, news, and tasks among others.
* shoppingList.js:  
Everything you need to work with the shopping lists in the system. Closely connected to budget. Also contains some of the functionality for statistics in the statistics tab.
* currency.js:  
The system allows specifying currency, so that it can be used when working with other currencies. The functionality is compactly contained here.
* tasks.js:  
The system uses tasks to remind the users of what to do when. This is contained here, including the notifications.
* tasksPrivate.js:  
The same as tasks, but contained to only a single user. These tasks can't be shared and will only notify the user who created them.
* budget.js:  
The economy behind all that is bought and/or sold. Contains most of the data that is used for statistics.
* news.js:  
This is for the posts that are made in groups. Posts are sorted by the time they are posted.
* notify.js:  
This finds and tells what needs to be notified about.
* recipe.js:  
This is all about the recipes and the food planning.