Switching runtimes

In OpenXR it is standard for each runtime to implement a mechanism for making it the current runtime. In Steam, the Oculus application or Windows MR portal there will be an option to switch to their runtime as the current OpenXR runtime.

Generally speaking end users will have a prefered runtime and not having a reason to switch when playing games that support OpenXR however developers may wish to test multiple runtimes to see if their game behaves. To make this easy Godot provides a small drop down in the right top corner with which you can switch the runtime Godot will use when testing:

[[images/switch_runtime.png]]

> Note that selecting a runtime in this dropdown only applies to your local session. It does not change the runtime used by other applications. Also if you are deploying to an external device this setting has no effect.

As OpenXR doesn't have a mechanism for registering runtimes that we can query Godot will check common locations for runtime configuration files.
The locations that are checked are conveniently stored in the `addons/godot_openxr/runtimes.json` json file. If you've installed a runtime in a nonstandard location or a runtime not currently present in this file you can add it.

> If the dropdown isn't shown in your editor please ensure the plugin is enabled: [[Enabling plugin features|EnablePlugin]]
