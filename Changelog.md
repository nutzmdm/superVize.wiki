# 1.5.0 : (not yet published)

Bugfixes :
 * fixed a bug that prevented login snackbars from appearing (they show connection errors)
 * Fixed a bug that generate a requests loop while application goes to background 
 * Fixed a bug on dashboard auto update
 * Fixed a bug in background update which meant that when the application was in the background, authentication might not 
   be possible
 * The operation when "Save credentials" was not checked was not the one expected

Improvments:
 * Add multi Centreon servers support (see login wiki page for more infos)
 * Add tooltips on login page
 * Minor UI improvments
 * Detect if network connection is available when app is on login page
 * Notifications improvments : App internal sound + vibrate (possibility to desactivate them in settings), they are now 
   grouped (groups "services" and "hosts")
 * Add 'about' page in settings
 * Add swipe from the left edge of the screen to show menu
 * Disable optimisations that prevented app to enter in Android DOZE mode. Consequences : background notifications will 
   work randomly. Local notifications will now be received when the app is in the foreground
 * Add possibility to restart or relaod a poller

***

# 1.0.0 :

initial version