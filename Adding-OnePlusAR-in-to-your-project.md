Just download the latest version of the framework [here](../tree/master/android/libs) and add the needed jar files in to you libs folder (oneplusar-v#.jar).

Then we need to setup our manifest adding the following lines before the ` <application> ` tag:

```xml
<!-- Minimum permissions for OnePlusAR -->
<uses-permission android:name="android.permission.CAMERA" />
    
<!-- For OnePlusAR this is not mandatory unless you want to load something from Internet (for instance images) -->
<uses-permission android:name="android.permission.INTERNET" />

<!--  OnePlusAR needs the following features-->
<uses-feature android:name="android.hardware.camera" />
<uses-feature android:name="android.hardware.sensor.accelerometer" />
<uses-feature android:name="android.hardware.sensor.compass" />
```

Once the Android Manifest is ready we can create the UI using an Android Layout XML or using Java code. For both of them we can use the `OnePlusARFragmentSupport ` or the ` OnePlusARFragment `. The following code shows how to use a XML layout:

```xml
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent" >

    <fragment
        android:id="@+id/oneplusarFragment"
        android:name="com.oneplusar.android.fragment.OnePlusARFragmentSupport"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

</FrameLayout>
```

Once we have the layout ready it is time to load it in our ` Activity `.

```java
private OnePlusARFragmentSupport mOnePlusARFragment;
// ...
@Override
public void onCreate(Bundle savedInstanceState) {
     super.onCreate(savedInstanceState);
     setContentView(R.layout.main);
     setContentView(R.layout.simple_camera);
     mOnePlusARFragment = (OnePlusARFragmentSupport) getSupportFragmentManager().findFragmentById(R.id.oneplusarFragment);
     // ...
}
```

The next step is to create the `World ` that holds the information related to the objects that need to be displayed in the app using augmented reality.

```java
World world = new World(context);

// The user can set the default bitmap. This is useful if you are
// loading images form Internet and the connection get lost
world.setDefaultBitmap(R.drawable.oneplusar_default_unknow_icon);

// User position (you can change it using the GPS listeners form Android
// API)
world.setGeoPosition(41.26533734214473d, 1.925848038959814d);

// Create an object with an image in the app resources.
GeoObject go1 = new GeoObject(1l);
go1.setGeoPosition(41.26523339794433d, 1.926036406654116d);
go1.setImageResource(R.drawable.creature_1);
go1.setName("Creature 1");

// Is it also possible to load the image asynchronously form internet
GeoObject go2 = new GeoObject(2l);
go2.setGeoPosition(41.26518966360719d, 1.92582424468222d);
go2.setImageUri("http://beyondar.com/sites/default/files/logo_reduced.png");
go2.setName("Online image");

// Also possible to get images from the SDcard
GeoObject go3 = new GeoObject(3l);
go3.setGeoPosition(41.26550959641445d, 1.925873388087619d);
go3.setImageUri("/sdcard/someImageInYourSDcard.jpeg");
go3.setName("IronMan from sdcard");

// And the same goes for the app assets
GeoObject go4 = new GeoObject(4l);
go4.setGeoPosition(41.26518862002349d, 1.925662767707665d);
go4.setImageUri("assets://creature_7.png");
go4.setName("Image from assets");

// We add this GeoObjects to the world
world.addOnePlusARObject(go1);
world.addOnePlusARObject(go2);
world.addOnePlusARObject(go3);
world.addOnePlusARObject(go4);

// Finally we add the Wold data in to the fragment
mOnePlusARFragment.setWorld(mWorld);
```

Now we have the app ready to show the GeoObjects. But we also want to capture events, for instance, when the user clicks on a GeoObject. For that we need to implement ` OnClikOnePlusARObjectListener `

```java
// ...
mOnePlusARFragment.setOnClickOnePlusARObjectListener(this);
// ...
@Override
public void onClickOnePlusARObject(ArrayList<OnePlusARObject> oneplusarObjects) {
		// The first element in the array belongs to the closest OnePlusARObject
		Toast.makeText(this, "Clicked on: " + oneplusarObjects.get(0).getName(), Toast.LENGTH_LONG).show();
	}
```

We also can capture the touch events using the ` OnTouchOnePlusARViewListener `:

```java
// ...
@Override
public void onTouchOnePlusARView(MotionEvent event, OnePlusARGLSurfaceView OnePlusARView) {

	float x = event.getX();
	float y = event.getY();

	ArrayList<OnePlusARObject> geoObjects = new ArrayList<OnePlusARObject>();
	
	// This method call is better to don't do it in the UI thread!
	// This method is also available in the BeyondarFragment
	getOnePlusARObjectsOnScreenCoordinates(x, y, geoObjects);

	String textEvent = "";
	switch (event.getAction()) {
	case MotionEvent.ACTION_DOWN:
		textEvent = "Event type ACTION_DOWN: ";
		break;
	case MotionEvent.ACTION_UP:
		textEvent = "Event type ACTION_UP: ";
		break;
	case MotionEvent.ACTION_MOVE:
		textEvent = "Event type ACTION_MOVE: ";
		break;
	default:
		break;
	}

	Iterator<OnePlusARObject> iterator = geoObjects.iterator();
	while (iterator.hasNext()) {
		OnePlusARObject geoObject = iterator.next();
		// ...
		// Do something
		// ...
	}
}
// ...
```
