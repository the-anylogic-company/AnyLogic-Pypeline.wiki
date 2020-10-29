## Basic usage

This section covers the primary way of communicating between your AnyLogic model and Python. For more advanced topics, such as 
There are two primary functions of the Communicator that you will be using:

1. run(String...)
 - This function is for statements that do _not_ have any sort of return value (e.g., import statements, variable assignments/updates)
	
2. runResults(String...)
 - This function is for statements that _do_ have an expected return value (e.g., calculations, retrieving variable values, function calls)
 - There is another variant of this function; see the section below for more information

Each take an argument of one or more strings (indicated above by the class – String – and ellipsis to mean one or more). When multiple strings are passed at once, they are treated as being on their own line. This is useful for tasks like importing multiple libraries in one call or writing loops. Some generic examples are shown in the images below:

![Basic usage-Run example 1](images/UsageBasic-runEx1.png)

![Basic usage-Run example 2](images/UsageBasic-runEx2.png)

Note: for multi-lined code, it does not matter how many spaces/tabs are used to indent; it only matters that the indentation is consistent (e.g., a double indentation should be twice the number of spaces/tabs as the first).

Each function returns a custom object type called Attempt. This object has two primary functions:

1. isSuccessful()
 - This function returns a boolean representing whether the Python call executed without errors

2. getFeedback([Class])
 - This function will return the result or response of the call to Python
 - Calling without any arguments will return a String. If you know the data type of the response in advance, you can optionally pass the class - represented by [Class] above.
 -  When commands fail to execute, the error message will be contained in the feedback
 - If using the `run` command, there will only be any feedback if the command failed to execute
 
---

### runResults shortcut
For runResults, there is a shortcut you can use to bypass the need to create an Attempt object.

The alternate follows the syntax:

 - runResults(Class, String...)
 
In this version, you can pass the class of the expected return type as the first argument. For example, instead of doing:

```
Attempt attempt = pyCommunicator.runResults("3+5");
int value = attempt.getFeedback(int.class);
```

You can do:

```
int value = pyCommunicator.runREsults(int.class, "3+5");
```