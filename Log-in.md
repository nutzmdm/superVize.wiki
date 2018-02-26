First, you probably want log in on your server.

You must use a username that has access rights to API on your server.

So, on your Centreon server, go to "_Configuration_ >> _Users_" and add the right "_REACH API_" to the user you are going to use.


![reach_api](https://github.com/nutzmdm/superVize/raw/master/images/Screenshots/wiki_config_user_on_server1.png)

Next, in the app, on the login page:
  * Enter an alias for your server. it is he who will appear in the list of servers in the application menu. This name is completely free.
  * Enter the server address, it should look like _http://www.mycompany.com/api_
  * Enter the username for which you gave the right "reach api"
  * Enter this user password

You can uncheck "Save credentials" if you want to disable automatic log in. In that case, credentials stay valids as long as you don't click "Exit" in application menu. Moreover, you can't register new servers from settings page.

<p align="center">
  <img src="https://github.com/nutzmdm/superVize/raw/master/images/Wiki/wiki_login_page.png" alt="Login page"/>
</p>

![login page](https://github.com/nutzmdm/superVize/raw/master/images/Wiki/wiki_login_page.png)