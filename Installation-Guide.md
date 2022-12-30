This is a run-down of basic configuration steps for the various programs involved. You can skip whatever you already have configured, or perhaps this will be helpful for getting these programs working, even if you're not using the filtering plugin itself.

# Logitech Drivers/Software
If using Joystick Gremlin, you could completely bypass Logitech's software. But the drivers seem to be necessary/better.

## Removing Logitech Drivers
If things aren't working, or the X56 devices aren't showing up in Windows itself, sometimes you need to delete the Logitech drivers and reinstall them.

This can be the case if you see "Driver Not Loaded" in the bottom right corner of the X56 H.O.T.A.S app (called HUD)
- Follow the steps [here](https://support.logi.com/hc/en-us/articles/360025175874--FAQ-X56-Space-Flight-H-O-T-A-S-), under "Uninstall a Logitech controller driver"

## [Re]Installing Logitech Drivers
To set up the drivers, install the X56 H.O.T.A.S app (called HUD)
- Download from the [support page](https://support.logi.com/hc/en-us/articles/360024844133--Downloads-X56-Space-Flight-H-O-T-A-S-), the first entry under **Windows 10**
- Alternately, here is a [direct download link](https://download01.logi.com/web/ftp/pub/techsupport/simulation/X56_HOTAS_x64_8_0_213_0.exe) from the same page
- Install and run
- You should see Driver Version [XXXX] in the bottom right of the app

# VJoy
All of the physical inputs from our devices will ultimately be filtered, and only non-Ghost Inputs will be passed along to a VJoy device. The VJoy device is the joystick that your game will see.

## Installation
To set up VJoy, install the latest build that is compatible with your computer
- Download the [latest release](https://github.com/jshafer817/vJoy/releases). There is another, newer fork that is not compatible with Windows 11 (as of January 2023)
- Alternately, here is a [direct download link](https://github.com/jshafer817/vJoy/releases/download/v2.1.9.1/vJoySetup.exe) from the same page

## Configuration
- Click tab **1**
- Click **Add Device**
- Configure that virtual device to have at least as many buttons as your device
   - Side note: no two VJoy devices can have the exact same configuration, so you may need to set more buttons than you need to distinguish two devices
   - Another Side note: add all axes, since Joystick Gremlin doesn't always map axes 1:1... sometimes physical axis 3 = virtual axis 6 etc
- Once satisfied, click **Apply**
- Now, close the app and reopen to do the next virtual device (if needed)
   - VJoy config seems to hang if you try to make multiple edits at once

# Hid Hide
Hid Hide ensures that our game, etc, can only see the **virtual** device, post-filtering, and not also the real joystick. This hides your real joysticks from any programs except the ones you specify

## Installation
- Download the [latest release](https://github.com/ViGEm/HidHide/releases)
- Alternately, here is a [direct download link](https://github.com/ViGEm/HidHide/releases/download/v1.2.98.0/HidHide_1.2.98_x64.exe) from the same page

## Configuration
- Add Joystick Gremlin's .exe to the white-list on the main page
- Switch to the **Devices** tab
- Double click on each physical device
- Check the box marked **Joystick** under that device
- Click the **Enabled** button at the bottom of the page

# Joystick Gremlin
Joystick Gremlin will be responsible for monitoring your physical joystick, passing those inputs to the plugin (which will filter them), and remapping them onto the VJoy device(s) you configured earlier

## Installation
- Download the [latest release](https://whitemagic.github.io/JoystickGremlin/download/)
- Alternatively, here is a [direct download link](https://github.com/WhiteMagic/JoystickGremlin/releases/download/Release_13.3/Joystick.Gremlin.R13.3.msi) from the same page

## Calibration
This is just a Joystick Gremlin thing, not a plugin thing, but it's a good step to take
- Click **Tools > Calibration**
- Select a physical device
- Move every axis through it's full range of motion (min to max), and then recenter it
- When all axes are completed, click **Centered** to grab those values
- Click **Save** to make sure JG is using the whole axis range
- Repeat with any other physical devices

## Installing the Plugin
- Download the [latest release](https://github.com/high-the-memory/ghost-input-filter/releases) of the plugin
- Unzip and save somewhere you can find it
- In Joystick Gremlin, go to the **Plugins** tab
- Click **Add Plugin**
- Navigate to and add **ghost-input-filter.py**

## Configuring the Plugin
This is where the fun begins...
- Click the **Gear** icon on the default instance
- Enter a label for the device ("Stick","Throttle",etc)
- Enter the GUIDs for the Physical and Virtual device
   - Click **Tools > Device Information**
   - Triple click the **GUID** for the physical device you want
   - Copy and Paste into the **Physical Device GUID** form
      - Should be of the format:  {EA5A1C90-8616-11ED-8002-444553540000}
   - Repeat with the **Virtual Device GUID** that you want to map to
The other options should work as default, but you can hover over their labels to see a description of what they do

### Notes
Out of the box, this plugin will map all of your buttons, axes, and hats to VJoy devices. This is similar to Joystick Gremlin's 1:1 Mapping preset

If you want to map axes or hats yourself using the Joystick Gremlin GUI (for example, so you can apply your own Response Curves, etc)
- Deselect **Axis Remapping Enabled?** or **Hat Remapping Enabled?** as needed

Also, any time you change settings for the plugin:
- **Disable and Reenable** Joystick Gremlin for the new settings to take effect

## Saving the Profile
In Joystick Gremlin, all of your bindings and plugins are saved to a single file.

Use **File > Save Profile** to keep everything you've set up

## Monitoring
You can see real-time results from your mappings, to ensure everything is working correctly.

1. Input Viewer

   - Click **Tools > Input Viewer**
   - Select the Physical and Virtual axes/buttons/hats
   - Click and move things around to see the virtual results
   - Try clicking multiple buttons at the same time... they should not be transmitted to the VJoy device
      - This threshold defaults to ~50ms.
      - Button presses that are farther apart than that will be transmitted

2. Log

   - Click **Tools > Log display**
   - The **User** tab will show the output from the pluging
   - Anytime a ghost input is detected and blocked, it will be logged here
   - Any time you want, hit F8 (by default) to generate a summary
      - This shows an overview for each device, including:
         - Number of button presses allowed
         - Number of button presses blocked (ghost inputs)
         - Percentages, rates, breakdowns by button and by simultaneity (how many buttons at once were triggered)

# Final Step
Once everything is working, you just need to boot up your game and redo your mappings (since they were likely using the Physical device before, but now we want to map the VJoy device instead)

Unfortunately, there's not a very easy way to do this automatically (depending on the game and your comfort level with editing the binding files yourself).

After that, have fun!!