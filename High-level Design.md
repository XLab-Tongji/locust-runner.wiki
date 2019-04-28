# High-level Design 

## Prototype Design 

#### Sign in

![signin](images/outline_design/prototype_signin.png)

The initial page of Sign in.

#### Register

![prototype_register](images/outline_design/prototype_register.png)

Input basic information to register for easyload.

#### New test

![prototype_newtest](images/outline_design/prototype_newtest.png)

Input task name, host, hatch rate, run time and users to start a test.

#### Results

![prototype_results](images/outline_design/prototype_results.png)

Check results of current test or view previous tests.

## Business Architecture 

![business architecture](images/outline_design/Business_Architecture.png)

Our project is devided into two systems, the Loadtest System and the User System. 

In the three layer shown above, **View Layer** is about use cases of each system, which refers to create new test and view previous tests in Loadtest System, as well as signing operations in User System.

**Control Layer** demonstrates artifacts in our codes used for controlling each system, which is controllers in MVC view. Locust runner runs load tests using Locust(a load testing tool we use). Meanwhile, Data manager    collects data from a csv file provided by Locust. In User System there are Database mapper which implements database manipulation via SQL statements, as well as Verificator which verifies users action like "register" and "change password" by sending E-mail to them so as to confirm the action.

**Model Layer** includes data models used by two systems, "Report" and "User" are in common. 


## Technology Architecture 

![technology architecture](images/outline_design/TechArchitecture.png)

Technology Architecture is also divided into three parts. Above are frameworks and technology stack we've used. 

## Data Models 

### Entity-Relation Design 

A ternary relationship between table user,locust_data and report.

![ER sample](images/detailed_design/ER_diagram.png)

### Database Design 

**Table: user**

_Contains information of users._

| Column | Type | Description |
|:---:|:---:|:---|
| account | varchar(255) | primary key, identifier |
| username | varchar(255) | name of the user |
| password | varchar(255) | password of the user |
| company | varchar(255) | company infomation |

**Table: owns**

_Relationship set used to correlate three tables._

|  Column   |     Type     | Description                             |
| :-------: | :----------: | :-------------------------------------- |
|  account  | varchar(255) | foreign key references user.account     |
| report_id |   int(11)    | foreign key references report.report_id |

**Table: report**

_Stores attributes of reports._

|   Column    |     Type     |    Description     |
| :---------: | :----------: | :----------------: |
|  report_id  |   int(11)    |    primary key     |
| report_name | varchar(255) | name of the report |

**Table:locust_data**

_Collects data from locust testings._

|        Column         |   Type   |               Description               |
| :-------------------: | :------: | :-------------------------------------: |
|      scenario_id      | int(11)  |           id of the scenario            |
|       requests        | int(11)  |           total requests sent           |
|       failures        | int(11)  |             total failures              |
| median_response_time  | int(11)  |         median time of response         |
| average_response_time | int(11)  |        average time of response         |
|   min_response_time   | int(11)  |        minimum time of response         |
|   max_response_time   | int(11)  |        maximum time of response         |
| average_content_size  | int(11)  |          average content size           |
|  request_per_second   | int(11)  |           request per second            |
|       date_time       | datetime |       receive time of this record       |
|       report_id       | int(11)  | foreign key references report.report_id |

## Interface Specifications 

### */workload*

#### Description

Get the parameters locust needed and run it, display the results on the website.

|                |              |
| -------------- | ------------ |
| Request Method | Post         |
| Authorization  | Not required |

#### Parameters

|    Name    |    Description     | Required |   Schema    |
| :--------: | :----------------: | :------: | :---------: |
| scenarioId | Scenario specified |   Yes    | number(int) |
|  clients   | clients simulated  |   Yes    | number(int) |
| hatchRate  | clients hatched/s  |   Yes    | number(int) |
|  runTime   |   total runtime    |   Yes    | number(int) |
|    host    |    website URL     |   Yes    |   string    |
|  taskName  |     task name      |   Yes    |   string    |

#### Responses

reportId (a unique number for each task)

#### Request Sample

```java
scenarioId = 0;

clients = 10;

hatchRate = 10;

runTime = 10;

host = "http://www.baidu.com";

taskName = "task1";
```



### */history*

#### Description

Get a user's all history tasks

|                |              |
| -------------- | ------------ |
| Request Method | Get          |
| Authorization  | Not required |

#### Parameters

nothing

(as for the user account, it's saved in cookies)

#### Responses

```json
[
  {
    "report_id": "string",
    "task_name": "string"
  }
]
```

#### Request Sample

nothing



### */history/task_information*

#### Description

Get the the detailed information of a task

|                |              |
| -------------- | ------------ |
| Request Method | Get          |
| Authorization  | Not required |

#### Parameters

|   Name   |           Description            | Required | Schema |
| :------: | :------------------------------: | :------: | :----: |
| reportId | used to specify tasks to display |   Yes    | string |

#### Responses

```json
[
  {
    "averageContentSize": "string",
    "averageResponseTime": "string",
    "dateTime": "2018-12-16T15:36:32.195Z",
    "failures": "string",
    "maxResponseTime": "string",
    "medianResponseTime": "string",
    "minResponseTime": "string",
    "reportId": "string",
    "requestPerSecond": "string",
    "requests": "string",
    "scenarioId": "string"
  }
]
```

#### Request Sample

```java
reportId = 1;
```



### */download*

#### Description

Download a csv file which include all the data of a task

|                |              |
| -------------- | ------------ |
| Request Method | Get          |
| Authorization  | Not Required |

#### Parameters

|   Name   |            Description            | Required | Schema |
| :------: | :-------------------------------: | :------: | :----: |
| reportId | used to specify tasks to download |   Yes    | string |

#### Responses

a csv file

#### Request Sample

```java
reportId = 1
```



### */user/login*

#### Description

For the user to login the system

|               |              |
| ------------- | ------------ |
| Request       | Post         |
| Authorization | Not required |

#### Parameters

|   Name   |   Description   | Required | Schema |
| :------: | :-------------: | :------: | :----: |
| account  |  user's E'mail  |   Yes    | string |
| password | user's password |   Yes    | string |

#### Responses

```json
//No account exists
{
  "state": 0,
  "msg": "This id doesn't exist!",
  "data": null
}

//password is error
{
  "state": 0,
  "msg": "Wrong password!",
  "data": null
}

//successful
{
  "state": 1,
  "msg": "Successful!",
  "data": {
    "account": "123456@qq.com",
    "company": "Tongji University",
    "company_size": "1000",
    "job": "Student",
    "password": "123456",
    "username": "abcd"
  }
}
```

#### Request Sample

```java
account = "123456@qq.com";
password = "123456";
```



### */user/logup*

#### Description

for the user to sign up

|                |              |
| -------------- | ------------ |
| Request Method | Put          |
| Authorization  | Not required |

#### Parameters

|   Name   | Description | Required | Schema |
| :------: | :---------: | :------: | :----: |
| account  |   E'mail    |   Yes    | string |
| password |  password   |   Yes    | string |
| username |  username   |   Yes    | string |

#### Responses

```json
//account is already exist
{
  "state": 0,
  "msg": "The account has already been registered!",
  "data": null
}

//successful
{
  "state": 1,
  "msg": "Successful!",
  "data": {
    "account": "12345@qq.com",
    "company": null,
    "company_size": null,
    "job": null,
    "password": "12345",
    "username": "abcde"
  }
}
```

#### Request Sample

```java
account = "12345@qq.com";
password = "12345";
username = "abcde";
```



### */user/out*

#### Description

for the user to sign out

|                |              |
| -------------- | ------------ |
| Request Method | Get          |
| Authorization  | Not required |

#### Parameters

nothing

#### Responses

```json
{
  "state": 1,
  "msg": "Successful!",
  "data": null
}
```

#### Request Sample

nothing



### */user/update*

#### Description

for the user to modify personal information

|                |              |
| -------------- | ------------ |
| Request Method | Patch        |
| Authorization  | Not required |

#### Parameters

|     Name     |     Description     | Required | Schema |
| :----------: | :-----------------: | :------: | :----: |
|   company    |       company       |   Yes    | string |
| company_size | the size of company |   Yes    | string |
|     job      |         job         |   Yes    | string |
|   username   |      username       |   Yes    | string |

#### Responses

```json
{
  "state": 1,
  "msg": "Successful!",
  "data": {
    "account": "123456@qq.com",
    "company": "Tongji University",
    "company_size": "1000",
    "job": "Student",
    "password": "123456",
    "username": "abcd"
  }
}
```



### */user/update/password*

#### Description

for the user to change password

|                |              |
| -------------- | ------------ |
| Request Method | Patch        |
| Authorization  | Not Required |

#### Parameters

|   Name   | Description  | Required | Schema |
| :------: | :----------: | :------: | :----: |
| password | new password |   Yes    | string |

#### Responses

```json
{
  "state": 1,
  "msg": "Successful!",
  "data": {
    "account": "123456@qq.com",
    "company": "Tongji University",
    "company_size": "1000",
    "job": "Student",
    "password": "123456",
    "username": "abcd"
  }
}
```

#### Request Sample

```java
password = "123456";
```



### */user/verification*

#### Descrition

for the mail verification

|                |              |
| -------------- | ------------ |
| Request Method | Get          |
| Authorization  | Not required |

#### Parameters

nothing

#### Responses

```json
//successful
{
  "data": "dsa342",
  "msg": "Successful!",
  "state": 1
}

//fail
{
  "data": null,
  "msg": "Wrong verification code!",
  "state": 0
}
```
