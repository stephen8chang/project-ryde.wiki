#### Project Summary
Project Ryde is a HaaS that utilizes the concepts of Uber and Lyft, but is a luxury experience limited to automated and/or electric cars. This project is currently headed by Stephen Chang, Norman Wang, Harish Rajanala, Dhiraj Manukonda, and Yash Dhaduti.

The following project will use the following Kaggle datasets about car locations and car specs:
[Car Locations](https://www.kaggle.com/gidutz/autotel-shared-car-locations)
[Car Specs](https://www.kaggle.com/doaaalsenani/usa-cers-dataset)

#### Sketch


#### Tools and Approaches
For our tech stack, we have chosen the following tools:
* Frontend: JavaScript (React.js)
* Backend: Python (Flask) and MongoDB
* Hosting: Google Cloud
* Unit and Software Testing: PyTest

#### Feature Summaries
* Login and Authentication
** This authentication system will include asking for name, phone, email, username, and password to create an account in the system. The database will include said information, as well as times of login.

* Storage Through MongoDB Database
** This will include user and manager accounts, and queries made from users to retrieve information about available car locations, car details, etc. 
** This will also include details about each car's battery levels, specs, and other information needed to maintain it for customers

* Google Maps Interface / Main Menu
** This page of the HaaS application will utilize a Google Maps API to create a simple map interface, including the user's location. They can input their location of pickup as well as their destination, which will display the best route as well as service an electric car from Ryde. 

* Display Available Cars In Area
** In the maps interface, available cars within the area close to the area will also be shown.

* Descriptions and Stats Pages For Each Car
** A mini pop-up upon clicking cars on the map interface to monitor the battery levels as well the car specs of each car.

* Menu Sidebar
** Small side menu that allows the user to navigate user settings, past trips, FAQ, and other pages much easier.

* Cloud Hosting on Google Cloud
** Google Cloud will be used to keep the website running all times to customers who may need a ride at any time.

#### GitHub Usage and Conventions
labels on issues, branch naming conventions
* Issues
  * bug - Active bug on a current feature
  * feature - User story for new feature
  * help wanted - Need help from other collaborators 
* Branch Naming and Conventions
  * For any additional branches other than master, each should represent a single feature
  * Naming convention is as follows: "firstword-secondword-thirdword" and so on

