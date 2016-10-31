This app uses [OneSignal](https://onesignal.com/) for push notification delivery.

## Ionic - OneSignal SDK Installation
___
OneSignal's documentation for SDK installation may be found [here](https://documentation.onesignal.com/docs/ionic-sdk-installation).



## IFC Implementation
___
### player_id

OneSignal generates a player_id that is 
[generally tied to the app installation](https://documentation.onesignal.com/docs/frequently-asked-questions#section-when-does-the-onesignal-user-player-id-change-).

In IFC, this unique player_id is first saved to the Firebase user profile for the app user when that user creates an account for Firebase authentication.

_Auth.createProfile_ in _services.js_

	window.plugins.OneSignal.getIds(function(ids) {
	 	var profile = {
			id: uid,
			email: user.email,
			registration_date: Date(),
			player_id: ids.userId
		};
	ref.child("users").child(uid).set(profile);
	});

The player\_id is removed from a user's Firebase user profile when they logout. It is retrieved from OneSignal and saved to Firebase again when the user logs back in. Removing a user's player\_id from Firebase prevents notifications from being sent to users that have logged out.

## Sending Notifications
___
Notifications are sent using OneSignal's postNotification method used in the ChatsCtrl.

	var notificationObj = {
    	contents: {en: message},
    	include_player_ids: [sendPID],
    	data: {chanId: $stateParams.channelId},
    	android_group: $stateParams.channelId
	};
	
****contents**** - object - the notification's content.

****include_player_ids**** - array of strings - specific players to send the notification to.  

****data**** - object - a custom map of additional data that is passed to the receiver's app. In this case, it contains the unique channel ID so that clicking the notification can take a user to the correct channel.  

****android_group**** - string - Notifications with the same group will be stacked together. In this case, the group is identfied by channel ID.

## Notification Behaviors
___
The following describes the desired (Android) functionality of IFC:

### Notification on the recipient's device
1. Recipient is logged in and the app is not active.
2. Recipient is logged in, the app is active, but the user is not in the sender's chat channel.
3. Recipient is logged in but the device is off.

### No notification on recipient's device
1. Recipient is logged in and has Sender's channel open and the app is active.
2. Recipient is logged out.  
 
According to OneSignal, there are 3 options to handle displaying a message to users:

1. enableInAppAlertNotification - Enabling this setting will display an alert dialog in your app when a notification is received. NotificationOpened is still called so you can do additional processing.
2. enableNotificationsWhenActive Or inFocusDisplaying - Android Only - Enabling this setting will make it so notifications are always displayed in the notification area no matter what state your app is in.
3. Display your own in app notification - In NotificationOpened you can read the message and title of the message and display your own with your own code. isActive will be true when they are using your app when the notification was received.

This app should have the ability to show notifications while the app is active, so, with the second option, received notifications will always be shown on Android devices. Because of this, we need a way to prevent notifications from being sent if they should not be displayed. To do this, the status of the recipient (stored in Firebase) is checked at the time the sender sends a message.

In ChatsCtrl:

	userRef.child("onlineStatus").once("value", function(statusSnap) {
			if (recipientId != user.uid && statusSnap.val() != $stateParams.channelId) {

If the recipient of the message has a status showing that they are in the same channel, the notification isn't sent.

### Online Status
A user's online status can have 3 states.
1. Active
2. Inactive
3. [Channel ID]

Users are active when the app is active but not in a specific chat channel. Users are inactive when the app pauses. When users are in a chat channel they have on online status showing the unique channel ID.

Online status is updated to the channel ID in ChatsCtrl when the user enters the channel.

	$scope.$on('$ionicView.enter', function() {
	...
		userRef.child('onlineStatus').set($stateParams.channelId);
	...
	});

Online status is updated to active in ChannelsListCtrl.

Online status is updated to inactive in app.js when the app goes inactive.

    $ionicPlatform.ready(function(FURL) {
        $ionicPlatform.on('pause', function() {
          var user = firebase.auth().currentUser;
    
          if (user != null) {
            var userRef = firebase.database().ref().child('users').child(user.uid);
            userRef.child('onlineStatus').set("inactive");
      }
    });


When the app resumes, the current state is reloaded so that the online status gets appropriately updated to active or channel ID. In app.js

    $ionicPlatform.on('resume', function() {
      $state.reload();
     });

When a user logs out, their player_id is removed from their user profile in Firebase, so no notifications will be sent to them. If a user remains logged in but their device is turned off, the notification should be held for 3 days by Apple or Google.

There is a "lastViewed" Firebase node nested in "channels." This node is updated with a timestamp when a user enters a channel (in ChatsCtrl $ionicView.enter), when a user exits a channel (ChatsCtrl $ionicView.beforeLeave), and when the app is paused while a user is in a channel (App.js $ionicPlatform.on('pause'...). The timestamp in "lastViewed" may be used in the future to determine what chat messages are new (to visually indicate new messages after a certain point).


