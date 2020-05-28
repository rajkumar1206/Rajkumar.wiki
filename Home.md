# Welcome to the Rajkumar Mini Quora wiki!

## Mini Quora Application

The preview of the **mini Quora Application** is in the following **[link, click here](https://xd.adobe.com/view/8d517f08-bc59-4479-7160-821470078a47-fb60/)** where you `can navigate between tabs` and the *fully functional appliction will be published soon in play store.*

The preview of each prototype diagram is hosted in this **[link, click here](rajkumar1206.github.io/Rajkumar/)** There is detailed description with prototype in this link.

> I will official update this when i publish mini Quora application in playstore.
> Rajkumar R

# Previews
## 1. The preview of mini quora looks like:

![preiew img](https://github.com/rajkumar1206/Rajkumar/blob/master/assets/img/preview.png)

# Prototype models

## 1. The Use case diagram is as follows:

![Use Case Diagram](https://github.com/rajkumar1206/Rajkumar/blob/master/diagrams/a0dc8a8ee77e0dd42c0a3d532c62c717.svg)

Since the application is standalone application we don't have any secondary actor in the application, there is primary actor called actor which can interact with the system **Quora Application**, he can interact directly by
* Login
* Viewing posts
* Searching posts
* Asking Question
* Answering to posts
* Edit profile

These activity will interact with its own system dependencies which may be *include* tags or *exclude* tags which is represented by dotted lines. And some activities will interact with database. 

## 2. The Sequential FlowChart is as follows:

![Sequential FlowChart](https://github.com/rajkumar1206/Rajkumar/blob/master/diagrams/f7afe474fe67b4894bb1dddeafa6c569.svg)

The interaction of the actors and system is represented in vertical lines with exchange of messages and information by database, the interactive section is the section where any one of the event occurs at a time. The top in the diagram occurs first to so on to the bottom of the interaction. 

## 3. The ER Diagram is as follows:

![ERD](https://github.com/rajkumar1206/Rajkumar/blob/master/diagrams/1c90fe38f669ba247470b12a1e7c590c.svg)

The Entity Relationship diagram is mainly used to map the backend to database easily by understanding the proptype of ERD.
In our mini Quora application for interaction we will have 3 main collection of databases with the functions to CRUD operation and attribute to store the info of the entity.
The three collections are:

* User Info
* Question
* Answer

Each of the collection has primary key to identify the unique instance of collection, we have foreign key in Answer collection so that it links to the Question instance of the collection.

Each collection is linked with *one to many*
1. One user can have many question
2. One Question can have multiple user reply
3. One User can write multiple answer to posts



