OnePlusAR uses the class ` Logger ` to log the activity, if you want to enable/disable it just use the following code;

```java
// Enable logs.
Logger.DEBUG = true

// Disable logs.
Logger.DEBUG = false

// Disable OpenGL logs.
Logger.DEBUG_OPENGL = false;

// Enable OpenGL logs.
Logger.DEBUG_OPENGL = true;
```

[Here](../tree/master/android/OnePlusAR_Framework/src/com/oneplusar/android/util/Logger.java) you will find the source of the ` Logger ` class
