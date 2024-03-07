
# Introduction

The design of this system is rather simple and it does not have much complexity. There are service classes and exception classes and Response Model classes created to fulfil the requirement and ensure code readability and easy maintenance. Unit Tests are done for each function created and it is done intensively as frequent as I can to ensure I can test all corner test cases in JUnit.



# Design Breakdown

The system will split the data into two components (rules and message data).

The rules will consists of only two integers (0-9) and the message data is a string data excluding special characters.

Based on the requirements, there are two rules which represents two operations.
1. Reverse the String data
2. Encode the string data with MD5 hashing

There are only 3 major steps for validating and transforming the data.
1. Validate the message data structure
2. Prepare the required data components into two parts (rule and message data)
3. Transform the data based on the given rule








# Data Flow

![Drawing2](https://github.com/AngKokLeong/String-Reply-API/assets/53397893/bb9f1b94-940e-4efa-ad8c-f61cf1d7693d)


This diagram shows the flow of the system starting from the REST Controller which is the ReplyController and its associated steps to transform the data according to the rules specified.



![Drawing2(1)](https://github.com/AngKokLeong/String-Reply-API/assets/53397893/b99ad1b0-f65b-4d8b-a43f-86bdecbb8f38)

This diagram shows the process of ReplyMessageProcessor class's processMessage().



![Drawing2(2)](https://github.com/AngKokLeong/String-Reply-API/assets/53397893/5e0791f2-5470-45b5-8e62-98e96f61ec40)

This diagram shows the process of ReplyMessageDataTransformer class's transformData().



![Drawing2(3)](https://github.com/AngKokLeong/String-Reply-API/assets/53397893/e0ce8db3-b139-4c6c-aa09-6794ae10dedb)

This diagram shows the process of setting up rules and method name in hashmap by static means and process the rules to transform the data.
The intention initially for this ReplyMessageRuleMapper class was to utilize the information in application.properties however, I wasn't sure about this setup so I went for a simpler method to test and implement which is to initialize the hashmap key value via hard coding.

The purpose here is to show that the rule identifier which could be 1 or 2 is used to identify the method name of the method that contains the implementation of the rule to transform the message data.


The implementation in ReplyMessageRuleProcessor class is fairly straight forward and it contains the implementation of the rule to transform the message data.

# Limitation

There are some cases such as the use of #, % in the Postman test seems to bypass the checks however, the system returns the 400 response code with html code and it did not return the response body it is suppose to do.

I think the manipulation of the filter before passing to the Controller could resolve the issue. Due to time constraint, there are no action taken to resolve this issue.


# Development Methods

Each issue in this GitHub repository (String-Reply-API) contains the implementation for one function.
Each implementation have unit tests written to ensure that the functions are well tested before pushed to master branch.
A Pull Request is created to prepare for review and merge into master branch.
A Test evidence is commented in the comments section of the Pull Request as a form of screenshot to prove that the function are tested.
