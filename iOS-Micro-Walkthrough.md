Go to the Apple Developer Member Center - https://developer.apple.com/membercenter/index.action  

Go to Certificates, Identifiers & Profiles - https://developer.apple.com/account/overview.action  

![](https://cloud.githubusercontent.com/assets/246231/5607502/c490a2ec-9423-11e4-8664-cb7d52e47625.png)  

Go to Identifiers - https://developer.apple.com/account/ios/identifiers/bundle/bundleList.action  

![](https://cloud.githubusercontent.com/assets/246231/5607501/c48e1b6c-9423-11e4-9364-c79d9b563d9a.png)  

Register a new App ID:  

![](https://cloud.githubusercontent.com/assets/246231/5607500/c48a1e90-9423-11e4-86b4-6595077186b1.png)  

Make sure you select Explicit App ID:  

![](https://cloud.githubusercontent.com/assets/246231/5607499/c48a081a-9423-11e4-8eec-2b9f0688082a.png)  

The Bundle ID you fill in will need to be put into xCode once Meteor builds your package, make sure you remember it (I'll use `<bundle_id>` where you need it again).  

Under App Services, make sure you select Push Notifications:  

![](https://cloud.githubusercontent.com/assets/246231/5607498/c486ec70-9423-11e4-9427-6f961f242349.png)  

At the next screen click on submit.  


Now the "fun" starts! click on your new (or existing) App ID, make sure it has Push Notifications set as 'configurable':  

![](https://cloud.githubusercontent.com/assets/246231/5607492/c477d3e8-9423-11e4-9aed-5e054088e323.png)  

Click 'Edit' ... and follow along. Let the certificate dance begin!  
  


For Development/Production:  

![](https://cloud.githubusercontent.com/assets/246231/5607493/c47ae18c-9423-11e4-896d-b7031357d7b0.png)  

Under Development/Production SSL Certificate, click 'Create Certificate...'  

Pay close attention to Apple's CSR instructions here:  

![](https://cloud.githubusercontent.com/assets/246231/5607494/c47c2fd8-9423-11e4-95d6-5d9bee1ad4ee.png)  


![](https://cloud.githubusercontent.com/assets/246231/5607497/c485d7f4-9423-11e4-9166-d4f90d144ddf.jpg)  

(Bonus tip, don't have a key selected in your keychain so you get the generic menu item ' Request a Certificate from a Certificate Authority.'  In the Common Name field put in the name of your app)  


Once you have your file, click 'Continue'  

Choose your .certSigningRequest file and click 'Generate'  


Congrats, now click 'Download', so we can continue on!  Run the downloaded file to add it to your keychain.  


Find the new private key in your keychain and export it:  

![](https://cloud.githubusercontent.com/assets/246231/5607496/c47ff50a-9423-11e4-8c5f-3180f20af9ff.png)  

Name it properly, set file format to .p12 and click 'Save'.  Now enter a password, and click 'OK'. (You'll be asked for access to your keychain, enter your users password in the next field and click 'Always Allow').  


**TERMINAL TIME**  

_Let's create our .pem files_  

```
cd /location_of_certificate_and_key/
```
```
openssl x509 -in <your_certificate_file>.cer -inform der -out <your_certificate_file>.pem
```
```
openssl pkcs12 -nocerts -out <your_keyname>.pem -in <your_keyame>.p12
```  

Enter your chosen password from when you exported your .p12 file, then create a password for the .pem file (Bonus, just keep it the same, ie enter the same password 3 times.)  


**Test your cert and key:**  

_DEV:_  
```
openssl s_client -connect gateway.sandbox.push.apple.com:2195 -cert <your_certificate_file>.pem -key <your_keyname>.pem
```

_PROD:_
```
openssl s_client -connect gateway.push.apple.com:2195 -cert <your_certificate_file>.pem -key <your_keyname>.pem
```  

**On success you will see:**  

```
Verify return code: 0 (ok)
```
  

Otherwise something is probably wrong with your key or you can't connect to the server, scroll up to see relevant error messages.  


Upon success, add the two .pem files to the `<project_root>/private directory` (create the directory if it doesn't exist).  


Create `config.push.json` in your `<project_root>` and fill use this template, changing the data to match your password, file names (just the filename, as it expects them to be in the private directory already), and gateway.  


_DEV:_
```javascript
{
  "apn": {
    "passphrase": "<your_password>",  
    "key": "<your_keyname>.pem",
    "cert": "<your_certificate_file>.pem",
    "gateway": "gateway.sandbox.push.apple.com"
  },
  "production": false
}
```

_PROD:_
```javascript
{
  "apn": {
    "passphrase": "<your_password>",  
    "key": "<your_keyname>.pem",
    "cert": "<your_certificate_file>.pem",
    "gateway": "gateway.push.apple.com"
  },
  "production": true
}
```

**Now set Push.debug=true; however you like on your server, either in server.js or:**  
```javascript
if (Meteor.isServer) {
  Meteor.startup(function () {
    Push.debug=true;
  });
}
```  

Then build your app and start your server by using:  
```
meteor run ios-device --mobile-server <local_ip>:<local_port>  
```

Let the project open in xCode and make sure the Bundle Identifier is set properly to the `<bundle_id>` you created earlier.  


Still in xCode make your way over to Build Settings and select the view of ALL and scroll down to code signing and select the proper Provisioning Profile here (should be the same as your `<bundle_id>` from earlier):  

![](https://cloud.githubusercontent.com/assets/246231/5607495/c47eabf0-9423-11e4-8656-3055ed3bd4ff.png)  


Now select your iOS device as a build target:  

![](https://cloud.githubusercontent.com/assets/246231/5607491/c46cb828-9423-11e4-8192-64a6922156e6.png)  

Click the play button (Build and then run the current scheme)  

Now watch your meteor console, as the app opens you should see the deivce register it's APN token for us to be able to communicate with it via _Push.send()_  


**If so, let's try this now:**  

Press the home button on your device to 'de-focus' the app.  Open another terminal window, go to your `<project_root> `and run 'meteor shell'.  

**Once that loads paste this:**
```javascript
Push.send({from: 'push',title: 'Congratulations',text: 'You can now Push to this device!',query: {}});
```

**Gotchas (iOS)**

Debugging this can be a little finicky due to setting up the keys. 

 Assuming you received the 
```Verify return code: 0 (ok)``` message here are some problems to check for

* make sure config.push.json is in the `<project_root>`
* if you reference keys that don't exist you will get a nondescript error when starting the server ```meteor run ios-device --mobile-server 192.xxx.xxx.xxx:3000```
* make sure you have ```Push.debug=true``` and see ```(STDERR) WARNING: Push APN is in development mode``` when you start meteor

**Running the app**
 * Make sure your app prompts you for push permissions on first run.
 * Make sure your ```<widget id="myid">```in cordova-build-override/config.xml is the correct appID you set in your certificates and keys. In Xcode under build settings search for "provision" and make sure you have the proper provisioning profile. It will warn you if there is an issue with your provisioning profile and have a button "fix issue" however, this will most likely set it to a wild card, which you cannot use. Make sure your appID certificates match your appID project name in Xcode. If you have to change these, you will need to regenerate your keys and certificates with the updated appID.
  
**Errors when sending Push**

```Push.send({ from: 'Text', title: 'Hello', text: 'World', badge: 12, query: { }});```

 * ```Error: error:06065064:digital envelope routines:EVP_DecryptFinal_ex:bad decrypt``` is a bad password in config.push.json
 * if you swap your key and cert in config.push.json raix will throw an exception when you send


_This micro-tutorial will be updated based on feedback, so please actively create issues as you run into problems._