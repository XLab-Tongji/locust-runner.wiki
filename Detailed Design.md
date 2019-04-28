# Detailed Design 

## Process Flow Design 

![process](images/detailed_design/work_flow.png)

Process are shown above.

## Class Design 

In our application, classes are divided into modules. And Packages are correlated like this:

### Packages

![Package_tongji](images/detailed_design/Package_tongji.png)

Classes hidden in those packages are shown below:

### _Controller_

![Package_controller](images/detailed_design/Package_controller.png)

Two controllers are designed in order to take control of  two subsystems in our application. 

### _Service_

![Package_service](images/detailed_design/Package_service.png)

Our application is service-oriented, including five services named LocustService, UserService, HistoryService, MailService and ListenerService. Each of the services are implemented in package impl and interfaces are given to be invoked in the controllers above.

### _Mapper_

![Package_mapper](images/detailed_design/Package_mapper.png)

Mappers are used to connect to Mysql database via MyBatis. SQL statements are encapsulated into these mapper classes so as to managing data in persistence level.

### _Listener_

![Package_listener](images/detailed_design/Package_listener.png)

Listener is an abstract entity we've created to listen to locust reports. This entity is needed because locust data report file is constantly changing every few seconds. Changes will be captured by listener so that the newest data is able to be written into database.

### _Domain_

![Package_domain](images/detailed_design/Package_domain.png)

Here gives descriptions of entity classes:

---
### LocustParam

*com.tongji.domain*

_public class **LocustParam**_

Including parameters needed to run a test.

#### Fields

| Modifier and Type | Field      | Description            |
| :---------------- | :--------- | :--------------------- |
| *private Integer* | scenarioId | id of certain scenario |
| *private Integer* | clients    | total clients hatched  |
| *private Integer* | hatchRate  | clients hatched / s    |
| *private Integer* | runtime    | total run time         |
| *private String*  | host       | host URL               |

#### Methods

> getters

Get the appointed property's value.

**returns**

Interger or String.

**parameters**

None

> setters

Set the appointed property's value.

**returns**

None.

**parameters**

Integer or String.

> toString 

Returns a String of all attributes in this class.

**returns**

String.

**parameters**

None



### LocustResult

*com.tongji.domain*

_public class **LocustResult**_

Including attributes in an analysis report provided by Locust.

#### Fields

| Modifier and Type | Field               | Description               |
| :---------------- | :------------------ | :------------------------ |
| *private String*  | scenarioId          | id of certain scenario    |
| *private String*  | requests            | total requests sent       |
| *private String*  | failures            | total failures count      |
| *private String*  | medianResponseTime  | median response time      |
| *private String*  | averageResponseTime | average response time     |
| *private String*  | minResponseTime     | minimum Response time     |
| *private String*  | maxResponseTime     | maximum response time     |
| *private String*  | averageContentSize  | average contentSize       |
| *private String*  | requestPerSecond    | request / s               |
| *private Date*    | dateTime            | birth time of this record |
| *private String*  | reportId            | a unique id of one report |

#### Methods

> getters

Get the appointed property's value.

**returns**

Date or String.

**parameters**

None

> setters

Set the appointed property's value.

**returns**

None.

**parameters**

Date or String.

> toString 

Returns a String of all attributes in this class.

**returns**

String.

**parameters**

None



### HistoryTask

*com.tongji.domain*

_public class **HistoryTask**_

Including information of a previous test.

#### Fields

| Modifier and Type | Field       | Description               |
| :---------------- | :---------- | :------------------------ |
| *private String*  | report_id   | a unique id of one report |
| *private String*  | task_name   | name of the task          |
| *private String*  | scenario_id | id of certain scenario    |

#### Methods

> getters

Get the appointed property's value.

**returns**

String.

**parameters**

None

> setters

Set the appointed property's value.

**returns**

None.

**parameters**

String.

> toString 

Returns a String of all attributes in this class.

**returns**

String.

**parameters**

None



### UserInfo

*com.tongji.domain*

_public class **Userinfo**_

Including information of a user.

#### Fields

| Modifier and Type | Field    | Description               |
| :---------------- | :------- | :------------------------ |
| *private String*  | account  | a unique id of one report |
| *private String*  | company  | conpany name              |
| *private String*  | job      | job information           |
| *private String*  | password | password                  |
| *private String*  | username | name of the user          |

#### Methods

> getters

Get the appointed property's value.

**returns**

String.

**parameters**

None

> setters

Set the appointed property's value.

**returns**

None.

**parameters**

String.

> toString 

Returns a String of all attributes in this class.

**returns**

String.

**parameters**

None

---
