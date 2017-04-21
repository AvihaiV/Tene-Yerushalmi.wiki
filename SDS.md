# SDS - Software Design Specification

##  1. Main Product Features & Capabilities

### Introduction Document Goals
- This document will assist in arraigning our project by implement UMLs and charts.   
- Keeping our project medullary.
- Risk table and demands chart prioritizing.
- Keeping our project’s code simple and easy to track and use.

Capability:

|   | Ability | Risk | Description|
|---|------|----------|----------|
| 1 | Lack of database| High | Offering a free database or using an existing one |
| 2 | Creating new contact| High| Making sure that the database is usable |
| 3 | Generate GUI| High| Creating GUI that will be easy to use and clear to understand |
| 4 | Generate Posts| Medium | Creating a forum that support posting |
| 5 | App usage | Medium | Keeping user experience simple |

## Related Documentation
- [Risk Management](https://github.com/AvihaiV/Tene-Yerushalmi/wiki/Inception)
- [Team](https://github.com/AvihaiV/Tene-Yerushalmi/wiki/Team)
- [SRS](https://github.com/AvihaiV/Tene-Yerushalmi/wiki/SRS)
- [[SDS Review Summary]]

## 2. UML Modeling
### Class Diagrams
![](http://i65.tinypic.com/2qvbdx0.png)
### State-Chart Diagrams 
![ERD](http://i68.tinypic.com/14ngqrm.jpg)
### Sequence Diagrams
The user will insert in the form all the information necessary to create a report. once the form is full a query will be created and the main table will be sorted by this query.
   
![Sequence Diagram](http://i65.tinypic.com/2ng5wmg.jpg)

### State Diagrams

## 3. Persistence
  All database is currently saved in Hahot-Hameshulash organization using a main Excel file that contains all of the information required about the youthful.

## 4. Non-functional Requirements
- The user interface will be simple and intuitive for use.

- The user will not need to register to the system.

- The App will use an aranged excel file that will contain all data.

## 5. Risk Management
1- Low
3- High

|   | Risk | Severity | Probability | Response |Treatment Program |
|---|------|----------|-------------|----------|------------------|
| 1 | Competitors | 3| 1 |Work first on new feature ||
| 2 | New Technology | 2| 1|Take an online Mean course<br/> Build Prototype |support all versions of Microsoft Office|
| 3 | New Team | 1| 2 |Diversity will help us overcome problems |1.Learn to work together as a team 2.Work on our communicate|
| 4 | Team's experience | 2| 3|helping each other and helping by internet |1.Learn to work with new libraries on the flight. 2.assist our lecturer 3.google|
| 5 | App usage | 2| 2 |Make it too easier to use then excel |We will make prototype and present it to our clients|
| 6 | Work on exist DB | 3| 3|We will custom our app to the DB  |We will create Dedicated DB|
| 7 | The client have a lot requirements | 2| 2 |We ask the client to give us the must emergent requierments |We will have a lot of meetings with the client, and we will be in continuous communication|

## 6. User manual
- [User Manual](https://github.com/orbardugo/Hahot-Hameshulash/wiki/User-Manual)

## 7. Tests plan
In order to make sure that our program will create genuine reports and will show the correct and realistic statistics, there is a need in tests that will verify this issue.</br>
- After insert a new person to the BD there is a need to verify that all data was fully and correctly uploaded.
- Generate the correct query according to the form's information.
- Creating a genuine report that reflects the correct information. 