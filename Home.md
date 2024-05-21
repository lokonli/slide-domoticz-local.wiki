## Reset button


## After setup

If you follow the installation instructions Domoticz should create the following two devices for every slide you have.
* 'Blinds' device
* PushOn switch to trigger the slide calibration.

In my setup I've used two slides. The following devices have been created:

![slide_domoticz](https://github.com/lokonli/slide-domoticz-local/assets/22852111/8adda006-dfad-4ca5-9aba-fcceb23dd656)

![slide_domoticz_devices](https://github.com/lokonli/slide-domoticz-local/assets/22852111/6e25878d-2cfa-471c-b829-e6c2b92f4659)

## Updating the plugin
Open a terminal and go to the domoticz plugin folder for slide-local:

`
   cd ~/domoticz/plugins/slide-domoticz-local
`

Then update the plugin:

`
   git pull
`

and restart domoticz:

`
  sudo systemctl restart domoticz
`