BeyondAR uses the following sensors to provide the AR experience:

* Accelerometer
* Magnetic field

The values provided by this sensors is filtered in order to get a better user experience. If you need to access this data you could use the ` BeyondarSensorManager `.

To get notified when the sensors are updated just register your ` BeyondarSensorListener ` implementation:

```java
// Register the sensor listener
BeyondarSensorManager.registerSensorListener(mySensorListener);

// When we don't need to listen the sensors we need to unregister our listener
BeyondarSensorManager.unregisterSensorListener(mySensorListener);
```

Then when the sensor data is updated the listener will be called:

```java
@Override
public void onSensorChanged(float[] filteredValues, SensorEvent event) {
    //  Lets do something with the sensor's data
}
```