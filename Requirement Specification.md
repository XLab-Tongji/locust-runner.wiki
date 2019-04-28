# Requirement Specification

## Project Introduction

#### background

_**Definition of microservice**_

- A software development technique
- A variant of the service-oriented architecture (SOA)
- A collection of loosely coupled services

**Drawbacks**:Testing and deployment are complicated

The diagrams below demonstrate independence among each microservice module：

![Microservice_Databases](images/requirement_specification/Microservice_Databases.png)

Each microservice module possesses its own database:

![Microservice_Databases_with_a_new_service](images/requirement_specification/Microservice_Databases_with_a_new_service.png)

_**Load Tools**_

_Locust_

#### purpose of the project

This project aims at creating a set of complete interfaces, using Locust, to load test APIs provided by Sock Shop, which is a website constructed  in microservice architecture. In the end, test results will be collected and analysis charts can be drawn.

#### target users

- Microservices building group 
- Software testing people
- Data users of deep learning

#### boundary of the project 

![Boundary](images/requirement_specification/Boundary.png)



## Use Case Analysis 

### Use cases of the website 

![UseCase](images/requirement_specification/UseCase.png)

---

### _Sign up_

#### Description

This use case defines how users register for our website(easyload).

#### Participants

Users, user system in the server, mysql database.

#### Pre-condition 

This user account is not registered before.

#### Post-condition 

Back to the homepage.

#### Process Flow

1. Basic information is filled in the blanks, user clicks "Send Verification"

2. An E-mail with verification code is sent to the email address written by user.
3. User fills in the verification code in the register page and clicks "Sign Up"
4. An dialog is out suggesting that the registration is successful

#### Exceptions 

_Verification code is not correct_

An dialog is out suggesting that Verification code is not correct



### _Sign in_

#### Description

This use case defines how users sign in our website.

#### Participants

Users, user system in the server, mysql database.

#### Pre-condition 

This user account is already registered

#### Post-condition 

Go to the main page of the user.

#### Process Flow

1. User account and password is filled in the blanks, user clicks "Sign in"

2. An dialog is out suggesting that login successful.

#### Exceptions 

_Invalid account or password_

An dialog is out suggesting that the account or password is not correct



### _Sign out_

#### Description

This use case defines how users sign out our website.

#### Participants

Users, user system in the server.

#### Pre-condition 

This user is already signed in our website.

#### Post-condition 

Go to the main page of the user.

#### Process Flow

1. User clicks "Sign out" button

2. An dialog is out suggesting that logout successful.



### _Modify Information_

#### Description

This use case defines how users modify their information.

#### Participants

Users, user system in the server, mysql database.

#### Pre-condition 

This user is already signed in our website.

#### Post-condition 

Go to the main page of the user.

#### Process Flow

1. User clicks "Modify Information" button

2. Other information is filled in the blanks, user clicks "OK"

3. An dialog is out suggesting that user information is successfully modified



### _delete previous tests_

#### Description

This use case defines how users delete their previous tests.

#### Participants

Users, Loadtest system in the server, mysql database.

#### Pre-condition

This user is already signed in our website and has over one previous test.

#### Post-condition 

The record deleted has disappeared from the navigator bar.

#### Process Flow

1. User clicks  "delete" button under the test to be deleted in the navigator bar

2. A dialog is out ensuring this action
3. User clicks "OK" and the record is successfully deleted



### _Create new test_

#### Description

This use case defines how users create a new test.

#### Participants

Users, Loadtest system in the server, mysql database.

#### Pre-condition 

This user is already signed in our website.

#### Post-condition 

A dynamic chart page is displayed.

#### Process Flow

1. With Every parameter filled in the blanks, user clicks "Start testing!" 

2. A process bar is shown below implying that a test is ready to start



### _View previous tests_

#### Description

This use case defines how users view their previous tests.

#### Participants

Users, Loadtest system in the server, mysql database.

#### Pre-condition 

This user is already signed in our website.

#### Post-condition 

A static chart page is displayed.

#### Process Flow

User clicks  "Check for details" button under the test to be viewed in the navigator bar

---

### Use cases simulated in Sock Shop 

![Use Case sample](images/requirement_specification/UseCase_sockshop.png)

---

### _Register_

#### Description

This use case simulates users to register for Sock Shop.

#### Participants

Users, Sock Shop server.

#### Post-condition 

Registration successful and the user is automatically logged in. 

#### Process Flow

Users input basic information and click "register"

#### Exceptions 

_The username is already in use_

A dialog is out suggesting error(which is a failure in the testing results)



### _Browse Pages_

#### Description

This use case simulates users to browse Sock Shop.

#### Participants

Users, Sock Shop server.

#### Process Flow

Users browse homepage, catalogue page, cart page in sequence.



### _Add To Shop Cart_

#### Description

This use case simulates users to add items to their carts.

#### Participants

Users, Sock Shop server.

#### Pre-condition 

This user is already signed in Sock Shop.

#### Process Flow

Users click "add to cart" button in the information page of an item.



### _Payment_

#### Description

This use case simulates users to empty their carts.

#### Participants

Users, Sock Shop server.

#### Pre-condition 

This user is already signed in Sock Shop, with shipping address and credit card information completed.

#### Post-condition 

The item is shipped after payment.

#### Process Flow

Users click "pay" button in the shopping cart page and confirm their orders.

---

