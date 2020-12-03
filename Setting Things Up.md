## 1. Get Google Drive API Client ID, Client Secret, Folder ID and Refresh Token:


> **NOTICE**: Some education mailboxes may not be able to open the API. This is because the administrator does not have open permissions. You can use your own account to create the API.


  * **Enable Google Drive API for Your Account:**<br >

    * Here is the Link to Enable Drive API - [Click Here](https://console.developers.google.com/apis/api/drive.googleapis.com/overview?pli=1)

    * If You Have not Created any Project in Google Developer Console or if This is Your First Time Setup, It will Ask You to Create a New Project.

    * After Creating a New Project Enable the Drive Api.

  ![Enable Drive API](https://telegra.ph/file/7049f9b8172c109c08622.png)


  * **Create an OAuth client ID:**<br >

    * The first creation will allow you to configure the consent screen, fill in the application name and save it directly.

    ![Create OAuth Client ID](https://telegra.ph/file/10ef6b1ed149539bae8a5.png)

    * Select Desktop app (It may change when you visit here, please hit and try!)

    * Then you can see the client ID (client_id) and client secret (client_secret), copy and save it.

    ![Created Client](https://telegra.ph/file/f8f1298d5fe075216814f.png)


  * **Get refresh_token**<br >

    * [Install Rclone](https://rclone.org/downloads/)

    * Enter the `rclone config` command, the following message will appear, please follow as shown.

    ![Rclone Config](https://telegra.ph/file/36ce291b887038e99af00.jpg)
    ![Rclone Config 2](https://telegra.ph/file/e33b343a0258b5bca9e5d.jpg)

    * In the browser, you may encounter the prompt in the figure below, this is because the API was created by us and has not been verified by Google.

    ![Rclone Config 3](https://telegra.ph/file/ebc2ccdb7ce3b14c3ba5b.png)

  * **Get root directory ID (root)**<br >

    * The root directory here refers to the root directory displayed by G-Index, which can be any directory in your network disk. Open the network disk to locate a directory or shared directory, the code at the end of the URL in the address bar is the directory ID. If the personal network disk parameter is left blank, it is the root directory of the network disk.

    ```
    Example: https://drive.google.com/drive/u/1/folders/###########XYZ
    ```

## 2. Create a Cloudflare Account

  *[Click Here](https://www.cloudflare.com/) to Create a Cloudflare Account*

## 3. Create a Heroku account

  *[Click Here](https://heroku.com) to create a Heroku Account*


***It Looks like You have Completed all the Setting Ups Required for Deploying this G-Index. Now You Have Two Ways for Deploying the Backend which is as Follows. Select Whichever that is Easy for You.***

* *Method 1 - Using My Cli Deployer Tool - [Click Here](https://github.com/tks18/gindex-v4/wiki/Deploying-Backend---Method-%231)*
* *Method 2 - Using Git and Heroku CLI - [Click Here](https://github.com/tks18/gindex-v4/wiki/Deploying-Backend---Method-%232)*

<br ><br >

***[Go Back](https://github.com/tks18/gindex-v4/wiki/Basic-Steps)***<br>
***[Go to Next Page](https://github.com/tks18/gindex-v4/wiki/Deploying-Backend---Method-%231)***
