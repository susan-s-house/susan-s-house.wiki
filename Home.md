## **_SDS - Software Design Specification_**
***

## **Introduction Document Goals**
According to the use cases and the user stories we described on the SRS page before, we'll build a guideline scheme for our project. This Document will describe the system architecture.
The goals of design page are:
* Preparation for the realization of our software.
* Planning the system correctly and efficiently.
* Help us to split the tasks of the implementation between team members.
* Checking correctness of software design.
* Risk table and demands chart prioritizing.
* Realizing preparation clearly code.
* Focus on the developments we should think about in advance, before we start coding.
* In this document you will find several diagrams: Deployment diagram, Class diagram.


## **Main Use Case**
<a href="http://www.siz.co.il/"><img src="http://up419.siz.co.il/up1/bwmohivhyntt.jpg" border="0" alt="useCaseTable" /></a>


## **UML Modeling**
### **Deployment Diagrams**
<a href="http://www.siz.co.il/"><img src="http://up419.siz.co.il/up3/35ydzgzkdjuz.jpg" border="0" alt="DeploymentDiagram" /></a>


### **Class Diagrams**
<a href="http://www.siz.co.il/"><img src="http://up419.siz.co.il/up1/oxzndemdmgq0.jpg" border="0" alt="ClassDiagram" /></a>


## **Persistence**
The app code is written in JS, while we are using the REACT-NATIVE library so that we will be able to compile and create IPA & APK files.
The finale goal is to upload the app to the Google Play Store & IOS app store.
The communication between our servers and the D.B will be through the REACT-NATIVE-FIREBASE library.

For managing the data on the system we will divide the data using 3 collections:

The first one will be the USERS collection which will represent the different details of the users. in the collection for each user there will be a DOC that will contain different fields such as username, D.O.B, I.D, employee number, phone number and etc.

The second one will be the SHIFTS collection which will represent the users shifts. For each shift that the user will fulfil there will be a DOC that will contain a time stamp of the beginning of the shift, the and of the shift and the matching UID.

The third one will be the PRIVILEGE one which will represent the privileges of each user. This collection will contain a filed that represents the permissions of the user and the matching UID.      


## **Risk Management**

<a href="https://send.magicode.me/send-file/file/2653b8699b49844f2bbd19e7780909f9f2587044/view" border="0" alt="ClassDiagram" /></a>
