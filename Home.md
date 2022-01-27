# Welcome to the [Mobile XDK] – RazerMS Titanium!

This is the complete and functional Razer Merchant Services Titanium payment module that is ready to be implemented into Titanium project through simple copy and paste procedures. An example application project (MOLPayXDKExample) is provided for Razer Merchant Services XDK Titanium integration reference.

This plugin provides an integrated Razer Merchant Services payment module that contains a wrapper 'MOLPayXDK.js' and an upgradable core as the 'molpay-mobile-xdk-www' folder, which the latter can be separately downloaded at https://github.com/RazerMS/rms-mobile-xdk-www and update the local version.

# Installation

Step 1 - Import Razer Merchant Services modules
Drag and drop MOLPayXDK.js and molpay-mobile-xdk-www folder into the Resources folder in the application project folder (same level as the app.js) to perform all imports. Please copy both file and folder into the project.

Step 2 - For iOS 10 and above, add the following to the iOS plist through the tiapp.xml, this is required as the app will crash at the image save procedures if not implemented. <br>
`<key>NSPhotoLibraryUsageDescription</key>` <br>
`<string>Payment images</string>` <br>
`<key>NSPhotoLibraryAddUsageDescription</key>` <br>
`<string>Payment images</string>` <br>

Step 3 - Create a host container Titanium Window object <br>
`var hostWin = Ti.UI.createWindow();`

Step 4 - Instantiate Razer Merchant Services object <br>
`var molpay = require('MOLPayXDK');`

Step 5 - Create a view container Titanium View object for Razer Merchant Services payment UI <br>
`var molpayView = Titanium.UI.createView();`

Step 6 - Add Razer Merchant Services view into the Host Window container <br>
`hostWin.add(molpayView);`