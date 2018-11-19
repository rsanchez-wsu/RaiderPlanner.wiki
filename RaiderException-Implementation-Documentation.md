# Implementation of RaiderException
RaiderException is best used when it replaces an exception in a catch clause that is used often within the class. 

For the current implementation, RaiderException focusses on replacing the generic Exceptions that way if offers more usability and user-friendly operation. RaiderException aims to bring more readable errors to the users and its developers. 

In order to implement RaiderException, you must first evaluate how often the current exception is being used and what it is being used for. This will determine if the implementation is the right move. For example, in MainController.java, we can replace several instances of catching a generic Exception e with RaiderException because of the generic exception is only being used for returning the exception message. 

This code is a good example that RaiderException is the better choice. Eclipse automatically generated the catch block with a generic exception that doesn't offer anything more than to printing the message. Replacing Exception with RaiderException would enable the error to be stored in the Apache database for further analysis. 
```
catch (Exception e) {
    // TODO Auto-generated catch block
    e.printStackTrace();
}
```