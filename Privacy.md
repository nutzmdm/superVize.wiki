# Credentials storage:

If you CHECK the box 'save this information' during your connection:

 * Your credentials are saved within the application in order to permit automatic reconnection
 * They are not collected by the developer or shared.
 * They will be automatically deleted if you uninstall this application.

If you DO NOT CHECK the 'save this information' box when you log in:

 * Your credentials will be saved for the duration of the session only and will be automatically deleted
   when you exit the application by clicking on the 'Quit' button in the menu.
 * They are not collected by the developer or shared.

Because the monitoring server you are connecting to, is private, it is your responsibility to
to secure it. It is strongly recommended to configure your server for an SSL connection in order to encrypt
the exchanges between the application and the server hosting the API to which it connects.

# Permissions:

The following permissions are required:

 * INTERNET: so that the application can access the internet and display the information of your servers.
 * WAKE_LOCK: to handle background tasks like viewing notifications. In order to preserve the battery
   the update time in the background is adjustable and can be disabled.
 * ACCESS_NETWORK_STATE: to be able to pause the application in case of network loss.
 * RECEIVE_BOOT_COMPLETED: so that the application can be informed that your device has completed its startup cycle
   and that services can be started.