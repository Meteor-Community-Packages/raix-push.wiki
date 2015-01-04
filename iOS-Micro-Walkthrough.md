Go to the Apple Developer Member Center - https://developer.apple.com/membercenter/index.action
Go to Certificates, Identifiers & Profiles - https://developer.apple.com/account/overview.action
<image1>
Go to Identifiers - https://developer.apple.com/account/ios/identifiers/bundle/bundleList.action
<image2>
Register a new App ID:
<image3>
Make sure you select Explicit App ID:
<image4>
The Bundle ID you fill in will need to be put into xCode once Meteor builds your package, make sure you remember it (I'll use <bundle_id> where you need it again).
Under App Services, make sure you select Push Notifications:
<image5>
At the next screen click on submit.

Now the "fun" starts! click on your new (or existing) App ID, make sure it has Push Notifications set as 'configurable':
<image6>
Click 'Edit' ... and follow along. Let the certificate dance begin!

For Development/Production:
<image7>
Under Development/Production SSL Certificate, click 'Create Certificate...'
Pay close attention to Apple's CSR instructions here:
<image8>
<image9>
(Bonus tip, don't have a key selected in your keychain so you get the generic menu item ' Request a Certificate from a Certificate Authority.'  In the Common Name field put in the name of your app)

Once you have your file, click 'Continue'
Choose your .certSigningRequest file and click 'Generate'

Congrats, now click 'Download', so we can continue on!  Run the downloaded file to add it to your keychain.

Find the new private key in your keychain and export it:
<image10>
Name it properly, set file format to .p12 and click 'Save'.  Now enter a password, and click 'OK'. (You'll be asked for access to your keychain, enter your users password in the next field and click 'Always Allow').

TERMINAL TIME
Let's create our .pem files

cd /location_of_certificate_and_key/

openssl x509 -in <your_certificate_file>.cer -inform der -out <your_certificate_file>.pem

openssl pkcs12 -nocerts -out <your_keyname>.pem -in <your_keyame>.p12

Enter your chosen password from when you exported your .p12 file, then create a password for the .pam file (Bonus, just keep it the same, ie enter the same password 3 times.)

Test your cert and key:
DEV:
openssl s_client -connect gateway.sandbox.push.apple.com:2195 -cert <your_certificate_file>.pem -key <your_keyname>.pem
PROD:
openssl s_client -connect gateway.push.apple.com:2195 -cert <your_certificate_file>.pem -key <your_keyname>.pem

On success you will see:
Verify return code: 0 (ok)

Otherwise something is probably wrong with your key or you can't connect to the server, scroll up to see relevant error messages.

Upon success, add the two .pem files to the <project_root>/private directory (create the directory if it doesn't exist)

Create config.push.json in your <project_root> and fill use this template, changing the data to match your password, file names (just the filename, as it expects them to be in the private directory already), and gateway.

DEV:
{
  "apn": {
    "passphrase": "<your_password>",  
    "key": "<your_certificate_file>.pem",
    "cert": "<your_keyname>.pem",
    "gateway": "gateway.sandbox.push.apple.com"
  },
  "production": false
}
PROD:
{
  "apn": {
    "passphrase": "<your_password>",  
    "key": "<your_certificate_file>.pem",
    "cert": "<your_keyname>.pem",
    "gateway": "gateway.push.apple.com"
  },
  "production": true
}

Now set Push.debug=true; however you like on your server, either in server.js or:
if (Meteor.isServer) {
  Meteor.startup(function () {
    Push.debug=true;
  });
}

Then build your app and start your server by using: meteor run ios-device --mobile-server <local_ip>:<local_port>

Let the project open in xCode and make sure the Bundle Identifier is set properly to the <bundle_id> you created earlier.

Still in xCode make your way over to Build Settings and select the view of ALL and scroll down to code signing and select the proper Provisioning Profile here (should be the same as your <bundle_id> from earlier):
<image11>

Now select your iOS device as a build target:
<image12>
Click the play button (Build and then run the current scheme)
Now watch your meteor console, as the app opens you should see the deivce register it's APN token for us to be able to communicate with it via Push.send()!

If so, let's try this now:
Press the home button on your device to 'de-focus' the app.  Open another terminal window, go to your <project_root> and run 'meteor shell'.  Once that loads paste this:
Push.send({from: 'push',title: 'Congratulations',text: 'You can now Push to this device!',query: {}});

This micro-tutorial will be updated based on feedback, so please actively create issues as you run into problems.