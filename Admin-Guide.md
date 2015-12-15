1. [Admin](https://github.com/textbookmania/SkyBlue/wiki/Admin-Guide#admin)
2. [Registering as an Admin](https://github.com/textbookmania/SkyBlue/wiki/Admin-Guide#registering-as-an-admin)
3. [Admin Features](https://github.com/textbookmania/SkyBlue/wiki/Admin-Guide#admin-features)
4. [Adding to the Textbook List](https://github.com/textbookmania/SkyBlue/wiki/Admin-Guide#adding-to-the-textbook-list)
5. [Edit Textbook Information](https://github.com/textbookmania/SkyBlue/wiki/Admin-Guide#edit-textbook-information)
6. [Delete Textbook](https://github.com/textbookmania/SkyBlue/wiki/Admin-Guide#delete-textbook)
7. [View Students](https://github.com/textbookmania/SkyBlue/wiki/Admin-Guide#view-students)
8. [Banning Students](https://github.com/textbookmania/SkyBlue/wiki/Admin-Guide#banning-students)

# Admin
<p>If you are a developer that wishes to change or further develop this web application, something that you may wish to do is make yourself an admin.  As an admin, you gave some addition features to help maintain the site.</p>
[Back to top](https://github.com/textbookmania/SkyBlue/wiki/Admin-Guide)

## Registering as an Admin
To register as an admin, go to the **/config/** folder and access the **settings.development.json** file.  Here, you can add your username to the list of "admin_users" as shown below.
<p></p>
```
"admin_users": [
   "aljonp",
   "khongnaw",
   "kayama"
]
```
<p>You will know if you have admin power if you have a wrench by your username when you log in.</p>
<img src="https://raw.githubusercontent.com/textbookmania/SkyBlue/master/doc/AdminWrench.PNG" width="800">
<p></p>
[Back to top](https://github.com/textbookmania/SkyBlue/wiki/Admin-Guide)

# Admin Features
<p>The following section describes features that admins gain.</p>
[Back to top](https://github.com/textbookmania/SkyBlue/wiki/Admin-Guide)

## Adding to the Textbook List
<p>Admins are allowed to add new textbooks to the textbook list.</p>  
<img src="https://raw.githubusercontent.com/textbookmania/SkyBlue/master/doc/AddTextbookPage.PNG" width="800">
<p>To do this, click on your username in the top right corner of the screen.  Then click on "ADD TEXTBOOK".</p>
<img src="https://raw.githubusercontent.com/textbookmania/SkyBlue/master/doc/AddTextbook.PNG" width="800">
<p></p>
[Back to top](https://github.com/textbookmania/SkyBlue/wiki/Admin-Guide)

## Edit Textbook Information
<p>Admins are allowed to edit the information of a textbook listed.  To do this, click on the edit button of the textbook page.</p>
<img src="https://raw.githubusercontent.com/textbookmania/SkyBlue/master/doc/AdminEdit.PNG" width="800">
<p></p>
[Back to top](https://github.com/textbookmania/SkyBlue/wiki/Admin-Guide)

## Delete Textbook
<p>Admins are allowed to delete a textbook listed.  To do this, click on the delete button of the textbook page.</p>
<img src="https://raw.githubusercontent.com/textbookmania/SkyBlue/master/doc/AdminDelete.PNG" width="800">
<p></p>
[Back to top](https://github.com/textbookmania/SkyBlue/wiki/Admin-Guide)

## View Students
<p>Admins are allowed to view who's using the web application.</p>
<img src="https://raw.githubusercontent.com/textbookmania/SkyBlue/master/doc/StudentList.PNG" width="800">
<p>To do this, click on your username in the top right corner of the screen.  Then click on "VIEW STUDENTS".</p>
<img src="https://github.com/textbookmania/SkyBlue/blob/master/doc/ViewStudents.PNG" width="800">
<p></p>
[Back to top](https://github.com/textbookmania/SkyBlue/wiki/Admin-Guide)

## Banning Students
<p>Admins are allowed to ban students from using the web application.</p>
<img src="https://raw.githubusercontent.com/textbookmania/SkyBlue/master/doc/Banning.PNG" width="800">
<p>The student name will move from the student list to the banned list.  If the admin desires it, they can unban the banned person.</p>
[Back to top](https://github.com/textbookmania/SkyBlue/wiki/Admin-Guide)