Google maps module provides some utilities to plot a ` World ` object in to a the google maps view. To do that  first we need to import the jar file in to our libs folder (([jar](https://github.com/BeyondAR/beyondar/tree/master/android/libs/modules) & [src](android/BeyondAR_Framework/src-googlemaps)).

Once the jar is in our libs folder we set up our Android project to use the [google-play-services library](http://developer.android.com/google/play-services/setup.html).

Then we just need to write some little code in our activity:

```java
// ...
private GoogleMap mMap;
private GoogleMapWorldModule mGoogleMapModule;
// ...

@Override
protected void onCreate(Bundle savedInstanceState) {
     // ...
     mMap = ((SupportMapFragment) getSupportFragmentManager().findFragmentById(R.id.map)).getMap();

     // We create the world...
     mWorld = new World(this);
     // As we want to use GoogleMaps, we are going to create the module and
     // attach it to the World
     mGoogleMapModule = new GoogleMapWorldModule(context);
     // Then we need to set the map in to the GoogleMapModule
     mGoogleMapModule.setGoogleMap(mMap);
     // Now that we have the module created let's add it in to our world
     mWorld.addModule(mGoogleMapModule);
     
     // Now we fill the world
     // ...
}
```

The ` GoogleMapWorldModule ` will take care of drawing all the ` GeoObjects ` in the ` GoogleMap ` object. So we also can add the a listener to the map to get notify when a ` Marker ` is clicked and then we can check which ` GeoObject ` is belongs to the clicked  ` Marker `:

```java
@Override
protected void onCreate(Bundle savedInstanceState) {
     // ...
     mMap.setOnMarkerClickListener(this);
     // ...
}

@Override
public boolean onMarkerClick(Marker marker) {
     // To get the GeoObject that owns the marker we use the following
     // method:
     GeoObject geoObject = mGoogleMapModule.getGeoObjectOwner(marker);
     if (geoObject != null) {
          Toast.makeText(this, "Click on a marker owned by a GeoOject with the name: " + geoObject.getName(), Toast.LENGTH_SHORT).show();
     }
     return false;
}
```

## Example code
You can find the source code of a complete example [here](../tree/master/android/BeyondAR_Examples/src/com/beyondar/example/CameraWithGoogleMapsActivity.java).