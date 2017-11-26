Following is the hierarchy of our system Architecture.
## 1 : Data Layer Folder 
It will contain three main libraries.
### 1.1 : Domain Layer
In domain layer we import our database, we will use database first approach.
### 1.2 : Helper Moder
Helper Model will contain classes which we will use in our views for adding and editing data. this is to avoid direct accessing of database on front end.
### 1.3 : Data Layer
Data Layer will further consist of 2 Folders.
### 1.3.1 : Repository Interface
In repository Interface we will create interface for each controller, and nomenclature will be like.
IControllerNameRI.cs . Here will define all signatures which we will use for that particular controller.
### 1.3.2 : Repository Concrete
In this folder we will add classes to implement Repository Interface Classes.
Nomenclature will be like ContorllerNameRC.
## 2 : Service Layer
It will contain 2 Folders:
### 2.1 : Interface : 
In this Interface folder we create Interface and will contain the same signature as we define in Repository Interface in '1.3.1' . Nomenclature will be like IControllerNameService.cs
### 2.2 : Concrete 
In concrete folder we will add classes in which we will implement Interface '2.1' and will use data dependency Injection and will pass Instance of Repository Interface '1.3.1' to its constructor. Nomenclature will be like ControllerNameService.
## 3 : Logic Layer : 
In Logic layer we will define our controller , It will inherited from base controller and will use dependency Injection to 
call services here.
## 4 : Main Web Folder 
it will contain our master page, our views , scripts , java-scripts, Images,  etc.

