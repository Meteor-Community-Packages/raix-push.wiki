### RAIX:PUSH NEWBIE MANUAL
<small>by <a href="http://twitter.com/harryward05">Harry Ward</a></small>

### The MOST IMPORTANT raix:push setup test
Most of you newbies are going to screw up the certificate generation process and its going to drive you crazy. Raix includes this link in his IOS certificate generation tutorial and I highly recommend utilizing this <a href="http://www.raywenderlich.com/32960/apple-push-notification-services-in-ios-6-tutorial-part-1">great writeup by Ali</a>.

The final step to generating your key, has you test your .pem files against the sandbox server (or if you want to test production just remove sandbox from the command below:

##### development test command
<pre>openssl s_client -connect gateway.sandbox.push.apple.com:2195 -cert PushChatCert.pem -key PushChatKey.pem</pre>

##### production test command
<pre>openssl s_client -connect gateway.push.apple.com:2195 -cert PushChatCert.pem -key PushChatKey.pem</pre>

Running the <b>test command</b> will prompt you to enter the password you entered when you exported your .p12 file.

##### command response
If you created the certificate and .pem files, etc correctly you are going to get a response like this. If you get an error, it means you did something wrong and your best bet is to start over.

<pre>
---
New, TLSv1/SSLv3, Cipher is AES256-SHA
Server public key is 2048 bit
Secure Renegotiation IS supported
Compression: NONE
Expansion: NONE
SSL-Session:
    Protocol  : TLSv1
    Cipher    : AES256-SHA
    Session-ID: 
    Session-ID-ctx: 
    Master-Key: XXXXXXXXXXXXXXXXXXXX
    Key-Arg   : None
    Start Time: 1442776397
    Timeout   : 300 (sec)
    Verify return code: 0 (ok)
---
</pre>

If you get this response, you are golden.

### Next Steps

##### Make sure you have a config.push.json
_This is depreciating. See [Basic Config Example](https://github.com/raix/push/blob/master/docs/BASIC.md) for new method._
<pre>
{
  "apn": {
    "passphrase": "WHATEVER_PASSWORD_YOU_SET_ON_YOUR_P12_KEY",
    "key": "ios/apn-production/PushChatKey.pem",
    "cert": "ios/apn-production/PushChatCert.pem"
  },
  "apn-dev": {
    "passphrase": "WHATEVER_PASSWORD_YOU_SET_ON_YOUR_P12_KEY",
    "key": "iosGp/apn-dev/PushChatKey.pem",
    "cert": "iosGp/apn-dev/PushChatCert.pem"
  },
  "gcm": {
    "apiKey": "GET_THIS_FROM_GOOGLE_DEVELOPERS_CONSOLE",
    "projectNumber": GET_THIS_FROM_GOOGLE_DEVELOPERS_CONSOLE
  },
  "production":false,
  "badge": true,
  "sound": true,
  "alert": true,
  "vibrate": true
}
</pre>

##### Create a /server/pushMethods.js file to test
<pre>

Push.debug = true;

Push.allow({
    send: function(userId, notification) {
        return true; // Allow all users to send
    }
});

Meteor.methods({
    serverNotification: function(text,title) {
        var badge = 1
        Push.send({
            from: 'push',
            title: title,
            text: text,
            badge: badge,
            sound: 'airhorn.caf',
            payload: {
                title: title,
                text:text,
                historyId: result
            },
            query: {
                // this will send to all users
            }
        });
    },
    userNotification: function(text,title,userId) {
        var badge = 1
        Push.send({
            from: 'push',
            title: title,
            text: text,
            badge: badge,
            sound: 'airhorn.caf',
            payload: {
                title: title,
                historyId: result
            },
            query: {
                userId: userId //this will send to a specific Meteor.user()._id
            }
        });
    },
    removeHistory: function() {
        NotificationHistory.remove({}, function(error) {
            if (!error) {
                console.log("All history removed");
            }
        });
    },
});
</pre>

### FINAL STEPS

##### DEPLOY to blah.meteor server or utilize MODULUS
Your impatient instinct is going to make you jump to the app you have running on localhost and call the method you just created. DO NOT DO THAT.

<b>raix:push testing does not work from your local host</b>

Once you deploy your app to either a meteor or modulus server by running this...
<pre>meteor deploy blah.meteor.com</pre>
<pre>sudo modulus deploy</pre>

##### RUN YOUR APP with --mobile-settings

<pre>
meteor run ios-device --mobile-server blah.meteor.com --production
</pre>

once that runs its going to open up xCode - - plug in your device to your computer and select it from the available devices. (your device must have a provisioning profile - which is set up in the apple developer center <a href="https://developer.apple.com/account">https://developer.apple.com/account</a>.

Once you have the app succesfully launched on your phone, <b>it will prompt you saying 'Blah would like to send you push notifications<b>. If you see this, its a very good sign that this will work. Make sure you click 'YES' and once the app is loaded and everything looks good. <b>CLOSE YOUR APP</b>

<i>You cannot receive a push notification when the app is open on your phone, so whenever your testing make sure your app is closed.</i>

##### Execute your first test!!

1. navigate to your meteor web app (from computer web browser) (whatever you set --mobile-server to earlier is the url you need go to)

2. Open up your browsers developer console and click 'console' and run this command

<pre>Meteor.call('serverNotification','test','test')</pre>

It'll take a few seconds and you should see a push notification on your phone!!!

<img src="https://s3.amazonaws.com/f.cl.ly/items/1h2r0L3S0L0n400k1S3M/Screen%20Shot%202015-09-20%20at%2012.32.12%20PM.png">


If its not working
https://github.com/raix/push/issues/24


