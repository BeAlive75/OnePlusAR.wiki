BeyondAR framework offers a few tools to make easier the usage of the location tools provided by Android, this class is called ` BeyondarLocationHelper ` and is placed in the ` com.beyondar.android.util.location ` package.

To use ` BeyondarLocationHelper ` its needed to add ` ACCESS_FINE_LOCATION ` and ` ACCESS_COARSE_LOCATION ` permissions in the android manifest (before the ` <application> ` tag):

```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

Remember that the usage of the location sensors consume a lot of battery, so it is important to disable it when when is not needed, for that purpose ` BeyondarLocationHelper.enable() ` and ` BeyondarLocationHelper.disable(); ` are defined. For instance it is a good practice to disable the GPS sensors when the activity is not longer needed:

```java
void onResume(){
    // Enable GPS
    BeyondarLocationHelper.enable();
}
 
void onPause(){
    // Disable GPS
    BeyondarLocationHelper.disable();
}
```

In order to allow ` BeyondarLocationHelper ` to manage the location sensors it is required to parse the location system service:

```java
void onCreate(Bundle savedInstanceState){
    // ...
    BeyondarLocationHelper.setLocationManager((LocationManager) this.getSystemService(Context.LOCATION_SERVICE));
    // ...
}
```

When the ` BeyondarLocationHelper ` is ready you can register your own ` LocationListener `, add a ` World ` or a ` GeoObject ` to be notified when the location changes. Don't forget to remove the listeners when they are not longer needed.

```java
// With this method we request to have updated myWorld with the user location.
BeyondarLocationHelper.addWorldLocationUpdate(myWorld);

// Add a custom LocationListener that will be notified always with the best location available.
BeyondarLocationHelper.addLocationListener(myLocationListener);

// Specify a GeoObject to get updated with the user location.
BeyondarLocationHelper.addGeoObjectLocationUpdate(myGeoObject);
```

TODO: add link to java docs and create example code
