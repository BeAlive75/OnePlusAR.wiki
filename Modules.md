BeyondAR architecture allows you to create your own modules that can be attached to the framework to get a better access to the ` World ` object in order to perform other extra task like using [Google Maps](google-maps-module), or a [radar](radar-module) view.

The first thing that we need to do is to understand what do we need to implement in order to create our module. All the needed interfaces are located in ` com.beyondar.android.module ` package ( (here)[../tree/master/android/BeyondAR_Framework/src/com/beyondar/android/module] the source):

* ` WorldModule `: This interface will allow your module to be notified when some events occur like when the position has changed, a new object has been added/removed, the ` World ` is cleaned, etc. ([here](../tree/master/android/BeyondAR_Framework/src/com/beyondar/android/module/WorldModule.java) you will find the code).
* ` BeyondarObjectModule `: This interface allows your module to get notified when there are changes in a specific ` BeyondarObject ` ([here](../tree/master/android/BeyondAR_Framework/src/com/beyondar/android/module/BeyondarObjectModule.java) you will find the code).
* `GeoObjectModule `: This interface extends `BeyondarObjectModule ` and it have some extra code to make easier the control of the geo position of this kind of objects ([here](../tree/master/android/BeyondAR_Framework/src/com/beyondar/android/module/BeyondarObjectModule.java) you will find the code).

One of the main goals of `WorldModule ` is to add ` BeyondarObjectModule `/` GeoObjectModule ` to all the ` BeyondarObject `/` GeoObject ` in the ` World ` object. To do that make sure to add you own module when ` setup(World world) ` is called and when a new ` BeyondarObject ` is added:

```java
public void setup(World world) {
       // Lets store the world in our module in order to manage it
	mWorld = world;
        // First thing that we need to do if check if there is any object already placed in the world
        // if so we add our own BeyondarObjectModule to it
	addModuleToAllObjects();
}

@Override
public void onBeyondarObjectAdded(BeyondarObject beyondarObject, BeyondarObjectList beyondarObjectList) {
     if (beyondarObject instanceof GeoObject) { // Check if it is a GeoObject
        // We need to check if there is any of our own module already attached
        if (!beyondarObject.containsAnyModule(RadarPointModule.class)) { 
            // Then we just create it and add it
            RadarPointModule module = new RadarPointModule(this, beyondarObject);
            beyondarObject.addModule(module);
        }
    }
}
```

[Here](../tree/master/android/BeyondAR_Framework/src/com/beyondar/android/module/WorldModule.java) you will find all the methods that you need to override.

Once we have created the module we need to add it to the `World ` class, for that we just use the method ` myWorld.addModule(myModule) `.

```java
World myWorld = new World(context);
// add the module
myWorld.addModule(myModule);
```
