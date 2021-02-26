#### Project Summary
Project Ryde is a HaaS that services datasets to users in a manner similar to Amazon AWS. This project is currently headed by Stephen Chang, Norman Wang, Harish Rajanala, Dhiraj Manukonda, and Yash Dhaduti.

The project will use datasets from Kaggle. 

#### Sketch

[[https://github.com/stephen8chang/project-ryde/blob/main/image.jpg]]

#### Tools and Approaches
For our tech stack, we have chosen the following tools:
* Frontend: JavaScript (React.js)
* Backend: Python (Flask) and MongoDB
* Hosting: Google Cloud
* Unit and Software Testing: PyTest

#### Feature Summaries
* Login and Authentication
  * This authentication system will include asking for name, phone, email, username, and password to create an account in the system. The database will include said information, as well as times of login.

* Storage Through MongoDB Database
  * This will include user accounts, and queries made from users to retrieve information the datasets 
  * This will also include information about each dataset, including its name, the link, the dataset itself, etc.

* Main Menu of Datasets
  * This page of the HaaS application will utilize a simple gallery interface that utilizes pagination. The user will be able to scroll through the datasets that we have stored in our Mongo database. 

* Descriptions and Information Page For Each Dataset
  * A mini pop-up upon clicking the datasets themselves to view dataset name, dataset descriptions, the dataset itself, and more. 

* Menu Sidebar
  * Small side menu that allows the user to navigate user settings, viewed datasets, FAQ, and other pages much easier.

* Cloud Hosting on Google Cloud
  * Google Cloud will be used to keep the website running all times to customers who wish to order datasets at any time.

#### GitHub Usage and Conventions
* Issues
  * bug - Active bug on a current feature
  * feature - User story for new feature
  * help wanted - Need help from other collaborators 
* Branch Naming and Conventions
  * For any additional branches other than master, each should represent a single feature
  * Naming convention is as follows: "firstword-secondword-thirdword" and so on

