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
