BeyondAR framework allows the user to take a picture with the augmented reality world that is been rendered on the screen. 
<p align="center">
<img src="http://beyondar.github.io/beyondar/wiki/pictures/ar-screenshot.png">
</p>

This process is very simple, you just need to call `mBeyondarFragment.takeScreenshot(myOnScreenshotListener)` and prepare the listener (` OnScreenshotListener `):

```java
@Override
public void onClick(View v) {
    if (v == mTakeScreenShot) {
        // In this case the Activity implements OnScreenshotListener
        myBeyondarFragment.takeScreenshot(this);
    }
}

@Override
public void onScreenshot(Bitmap screenshot) {
    // When the picture is ready we will get the Bitmap. In this case a dialog is shown
    ImageDialog dialog = new ImageDialog();
    dialog.setImage(screenshot);
    dialog.show(getSupportFragmentManager(), "ImageDialog");
}
```
## Example code
You can find the source code of a complete example [here](../tree/master/android/BeyondAR_Examples/src/com/beyondar/example/CameraWithScreenShotActivity.java).

TODO: add javadocs to BeyondarFragment