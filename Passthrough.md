Passthrough

Passthrough is a new feature introduced on the Meta Quest and added to the OpenXR spec as a Meta extension. It is likely this implementation will be implemented by other vendors where the hardware supports a passthrough mode and promoted to core at some point. Keep in mind though that this feature is not guaranteed to be available.
Passthrough allow for the camera input on the headset to be used within the headset so the user can see the real world. This allows us to implement an AR like experience in a VR headset.

> Note that Passthrough was added in v1.1.1 of this plugin and requires the latest 3.4 release

If you are using the `first person controller` scene you can simply enable passthrough by checking the `Start Passthrough` option on the controller node:

[[images/start_passthrough.png]]

If you rather do this through code you will first need to create an instance of the `OpenXRConfig` object. You can do this the same way the `first person controller` does and assign the `OpenXRConfig.gdns` as the script to a node, or you can instance it in code as shown below:

```
var openxr_config = null

# Called when the node enters the scene tree for the first time.
func _ready():
	var config_gdns = load("res://addons/godot_ovrmobile/OvrInitConfig.gdns");
	if config_gdns:
		openxr_config = config_gdns.new()

func start_passthrough():
	if (openxr_config):
		if openxr_config.start_passthrough():
			return true
		else:
			return false
	else:
		return false

func stop_passthrough():
	if (openxr_config):
		openxr_config.stop_passthrough()
```

When passthrough has been started the background of the viewport should be set to transparent. The plugin will automatically set the background of the main viewport to transparent when passthrough is enabled but if you are using a separate viewport you will need to execute additional code. 

> A fix for a bug related to turning transparent background on/off is scheduled for the Godot 3.4.3 release, if you wish to toggle passthrough in your game you will need to be on that version or newer.
