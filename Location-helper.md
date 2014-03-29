BeyondAR framework offers a few tools to make easier the usage of the location tools provided by Android, this class is called ` BeyondarLocationHelper ` and is placed in the ` com.beyondar.android.util.location ` package.

To use ` BeyondarLocationHelper ` its needed to add ` ACCESS_FINE_LOCATION ` and ` ACCESS_COARSE_LOCATION ` permissions in the android manifest (before the ` <application> ` tag):

```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

Remember that the usage of the GPS consumes a lot of battery, so it is important to disable it when when is not needed, for that purpose ` BeyondarLocationHelper.enable() ` and ` BeyondarLocationHelper.disable(); ` are defined. For instance it is a good practice to disable the GPS sensors when the activity is not longer needed:

```java
void onCreate(Bundle savedInstanceState){
    BeyondarLocationHelper.setLocationManager((LocationManager) this.getSystemService(Context.LOCATION_SERVICE));
    // ...
}

void onResume(){
    // Enable GPS
    BeyondarLocationHelper.enable();
}
 
void onPause(){
    // Disable GPS
    BeyondarLocationHelper.disable();
}
```

` BeyondarLocationHelper ` offers a few methods to allow 
