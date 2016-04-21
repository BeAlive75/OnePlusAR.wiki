OnePlusAR architecture allows you to create your own plugins that can be attached to the framework, for instance to have a better access to the ` World ` object in order to perform other extra tasks like using Google Maps, or a radar view.

The first thing that we need to do is to understand what do we need to implement in order to create our plugin. The needed interfaces are located in the ` com.oneplusar.android.plugin ` package:

* ` WorldPlugin `: This interface will allow your plugin to be notified when some events occur, like when the position has changed, a new object has been added or removed, the ` World ` is cleaned, etc. ([here](../tree/master/android/OnePlusAR_Framework/src/com/oneplusar/android/plugin/WorldPlugin.java) you will find the code).
* ` OnePlusARObjectPlugin `: This interface allows your plugin to get notified when there are changes in a specific ` OnePlusARObject ` ([here](../tree/master/android/OnePlusAR_Framework/src/com/oneplusar/android/plugin/OnePlusARObjectPlugin.java) you will find the code).
* ` GeoObjectPlugin `: This interface extends ` OnePlusARObjectPlugin ` and it have some extra code to make easier the control of the geo position of this kind of objects ([here](../tree/master/android/OnePlusAR_Framework/src/com/oneplusar/android/plugin/OnePlusARObjectPlugin.java) you will find the code).

One of the main goals of ` WorldPlugin ` is to add `OnePlusARObjectPlugin `/`GeoObjectPlugin ` to all the ` OnePlusARObject `/` GeoObject ` in the ` World ` object. To do that make sure to add you own plugin in when ` setup(World world) ` is called and when a new ` OnePlusARObject ` is added:

```java
@Override
public void onOnePlusARObjectAdded(OnePlusARObject oneplusObject, OnePlusARObjectList oneplusarObjectList) {
     if (oneplusarObject instanceof GeoObject) { // Check if it is a GeoObject
        // We need to check if there is any of our own plugin already attached
        if (!oneplusarObject.containsAnyPlugin(RadarPointPlugin.class)) { 
            // Then we just create it and add it
            RadarPointPlugin plugin = new RadarPointPlugin(this, oneplusarObject);
            oneplusarObject.addPlugin(plugin);
        }
    }
}
```

When the plugin is ready we need to add it to the ` World ` class, for that we just use the method ` myWorld.addPlugin(myPlugin) `.

```java
World myWorld = new World(context);
// add the plugin
myWorld.addPlugin(myPlugin);
```

## Examples

There are a few examples to use plugins like the [Google Maps Plugin](google-maps-plugin) or the [Radar Plugin](radar-plugin).
