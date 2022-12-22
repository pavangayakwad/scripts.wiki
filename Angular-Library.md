**The best and simplest tutorial to create a library:**

https://medium.com/@tomsu/how-to-build-a-library-for-angular-apps-4f9b38b0ed11


**Adding new components to the library from the root of the project**

`ng g c date-control --project=my-library`


**Run the library in debug mode**

`ng build <name_of_the_library_project> --watch`

(Read more here: https://dev.to/sumitparakh/how-to-make-angular-app-watch-for-changes-in-angular-library-and-update-itself-2j79)


**Also run your application that is consuming this library**

`npm start`


**UI refresh**
Whenever you make changes to the library source, you need to refresh `(F5) the browser` of the consuming application.


------
Some useful discussions if needed: https://stackoverflow.com/questions/50775520/how-do-you-debug-an-angular-6-library
