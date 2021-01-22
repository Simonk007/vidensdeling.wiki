Click Supervisor  
Click Addon Store  
Click the 3 dots at top right  

Click repositories  
https://github.com/home-assistant/hassio-addons-development  
into the ‘Add repository’ line at the bottom, and click Add  
in the Addon Store, search for “Custom deps deployment” and install it  
Once installed, click on it and click Configuration  
Enter the following  

Copy to clipboard
```
pypi:
  - zha-quirks==0.0.51
apk: []
```
[Tuya 4 gang scene switch](https://community.home-assistant.io/t/tuya-4-gang-scene-switch/264164/5)  
after doing this, the switches are all available as events under my device named ‘Quad switch’

To make it easier to use, i then downloaded this blueprint, to create an automation by simply selecting device to manage, and what to do with it  
[ZHA - Tuya 4-button Scene Switch (TS0044)](https://community.home-assistant.io/t/zha-tuya-4-button-scene-switch-ts0044/265099)
