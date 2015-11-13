# Welcome
**c-534.io is an Integration Platform as a Service to easily connect systems using REST API.**

# Basic Concepts
##Microservice 
Main part of the c-534.io platform. Can connect to almost any REST API available. Basically a Microservice consists of 3 main parts: **Input Connector**, **Transormation** and **Output Connector**. See a diagram below:
![](https://github.com/C-534/documentation/blob/master/images/02_microservice_diagram.png)

##Input connector
It's the mechanism used to receive or send the data to the external system (e.g. using REST API). Source of the data is an "out_dict" variable from the **Transformation**.

##Transformation
It's converting the data from input connector to the data format acceptable by Output Connector using Python code. Below is an example of a simple transformation:

```Python
servicenow_notification = in_dict.get('data')

out_dict = {
  "Title": servicenow_notification.get('short_description'),
  "Description": servicenow_notification.get('description'),
  "TypeId": 246277520,
  "Priority": 1 
}
```

##Output connector
It's the mechanism used to send the data to the external system (e.g. using REST API). 