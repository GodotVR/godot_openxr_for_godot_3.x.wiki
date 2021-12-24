The OpenXR plugin makes developing for Android seemless with developing desktop XR experiences. Do note that many Android based devices are very constraint performance wise and we highly recommend using the GLES2 renderer.

> Currently the only Android based device supported is the Meta Quest. As Khronos is finalising the official Android support for OpenXR we will be able to offer further support soon.

As with any other Android device, please follow [the instructions in the official Godot documentation for deploying to Android](https://docs.godotengine.org/en/stable/getting_started/workflow/export/exporting_for_android.html#doc-exporting-for-android).

# Enable developer mode on the Quest

You can only deploy games to the Meta Quest if developer mode is turned on. You can do this from the Oculus support application installed on your phone. Please [follow the instructions on the Oculus developer site](https://developer.oculus.com/documentation/native/android/mobile-device-setup/#enable-developer-mode).

You should also install the ADB drivers mentioned on this page.

# Setting up the export template

The instruction in the official Godot documentation already has you configuring an export template in Godot but a few extra settings are needed.

Open the export settings again by opening the `Project` menu and selecting `Export...` and select the Android export template you created. If you haven't created it yet do so now by pressing `Add...` and selecting Android.

First make sure only the `Arm 64` architecture is selected:

[[images/android_architectures.png]]

Then scroll down to the `XR Features section`. In here the important setting is the `XR Mode` which should be set to `OpenXR`. 
Note that the other options shown here should be set according to your applications needs.

[[images/android_xr_features.png]]
