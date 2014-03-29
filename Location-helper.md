BeyondAR framework offers a few tools to make easier the usage of the location tools provided by Android, this class is called ` BeyondarLocationHelper ` and is placed in the ` com.beyondar.android.util.location ` package.

To use ` BeyondarLocationHelper ` its needed to add ` ACCESS_FINE_LOCATION ` and ` ACCESS_COARSE_LOCATION ` permissions in the android manifest (before the ` <application> ` tag:

```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

