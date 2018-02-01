## Course Registration App
***
## 1. Objective
This is a Course Registration Application where user tries to register for classes-based choice of interest. 

## 2. Features
This is a responsive website where it looks good on all devices like Desktop to Mobiles.

The user has options to select different options (Education, Semester and Career Option) in which he wants to register.

![Home](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab1/Index1.JPG)

All the fields are mandatory files. If the user clicks on submit button, without selecting all the options, the page throws validation error message and says, “Please select all options”.
The validation is done throw jQuery and the code is:

![jQueryValidation](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab1/jQueryValidation.png)

$(“education li a”). click function assigns the dropdown with the selected value. The last if part of the code does the validation where if all 3 inputs are null, then following error message is displayed.

![Validation Error](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab1/Validation.JPG)

Once, the user selects all options and click on Submit button, the use is prompted with available courses showing
* Instructor
* Course description, 
* Prerequisites, 
* Credit hours, 
* Duration,
* Ratings and reviews for each course and instructor by previous students,
* Links for similar courses on MOOCs are also been provided,
* An image and URL for each course

![Available Courses](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab1/Submit.JPG)

The available courses are shown in the jQuery grid (dataTables) which has search bar on the top to search among the courses and even to show how many entries per a page. The code is written in jQuery:

![jQuery Grid](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab1/DataTable.png)

If the user tries to search for a course in search box, the respective courses are shown

![Search](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab1/search.JPG)

The user can either click on the Image or the Registration URL link to redirect to course registration page with details of total and available seats.

![Available seats](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab1/Regsitration.JPG)

Once, the user clicks on Register button, he gets success message and the new available seats are shown. This is done using jQuery

![Success message](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab1/SuccessjQuery.png)

The application is a responsive application. It works good for difference screen sizes. The following screenshot shows application in different sizes:

Iphone and Galaxy S5

![Iphone8_S5](https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab1/Iphone%208_S5.JPG)

<p align="center">
  <img src="https://github.com/sampath1619/Web-Cloud-Mobile-Programming/blob/master/Documentation/Lab1/Ipad.JPG">
</p>

## 3. Technologies and Languages used:
* HTML
* CSS 
* JavaScript
* jQuery
* Bootstrap

## 4. References
* Bootstrap: https://www.w3schools.com/bootstrap/default.asp
* jQuery: https://www.w3schools.com/jquery/default.asp







