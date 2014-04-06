If you want to add a radar view you could use the Radar plugin ([jar](../tree/master/android/libs/plugins) & [src](../tree/master/android/BeyondAR_Framework/src-radar)).

<p align="center">
<img src="http://beyondar.github.io/beyondar/images/wiki/radar.jpg">
</p>

For that it is required to create the ` RadarView `, for instance with the layout file:

```xml
<FrameLayout
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_gravity="right|top"
    android:background="@drawable/radar_bg_small" >

    <com.beyondar.android.plugin.radar.RadarView
        android:id="@+id/radarView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:src="@drawable/radar_north_small" />
</FrameLayout>
```

Now it is time to get the view in our ` Activity ` and add the plugin to the ` World ` object.

```java
public void onCreate(Bundle savedInstanceState) {
    ...
    radarView = (RadarView) findViewById(R.id.radarView);
    // Create the Radar plugin
    mRadarPlugine = new RadarWorldPlugine(contex);
    // set the radar view in to our radar plugin
    mRadarPlugine.setRadarView(mRadarView);
    // Set how far (in meters) we want to display in the view
    mRadarPlugine.setMaxDistance(100);
    // and finally let's add the plugin
    mWorld.addPlugine(mRadarPlugine);
    ...
}
```

## Example code
You can find the source code of a complete example [here](../tree/master/android/BeyondAR_Examples/src/com/beyondar/example/SimpleCameraWithRadarActivity.java).