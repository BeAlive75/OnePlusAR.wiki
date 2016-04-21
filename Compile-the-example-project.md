OnePlusAR repository contains a simple project to show a few things that OnePlusAR can do ([here](../tree/master/android/OnePlusAR_Examples) the code).

The first thing that you need to know is that the example code uses a few [plugins](plugins), like [radar plugin](radar-plugin) or the [Google Maps plugin](google-maps-plugin). For the Google Maps Plugin you will need to use the [google-play-services library](http://developer.android.com/google/play-services/setup.html).

If you take a look at the ` libs ` folder you will see a few jar files:

* ` android-support-v4.jar `: To support older devices (more information [here](http://developer.android.com/tools/support-library/index.html))
* ` oneplusar-v#.jar `: The main jar that contains all the needed information to use augmented reality.
* ` oneplusar-googlemap-plugin-v#.jar `: This is the Google maps plugin used in [this example](../tree/master/android/OnePlusAR_Examples/src/com/oneplusar/example/CameraWithGoogleMapsActivity.java).
* ` oneplusar-radar-plugin-v#.jar `: This is the radara plugin used in [this example](../tree/master/android/OnePlusAR_Examples/src/com/beyondar/example/SimpleCameraWithRadarActivity.java).

The ` libs ` folder also contains a few ` .properties ` files, these are used to specify where are placed the jar files with the source code (in the example project they are in the ` sources-ext ` folder.

The example project uses the class ` CustomWorldHelper ` to create the a common ` World ` among all the examples.