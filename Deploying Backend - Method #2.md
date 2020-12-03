***Deploying Backend - Method 1***: *Deploy the Backend Using Git and Heroku CLI Manually Deploying the Backend Server.*

## Install the Latest Nodejs Version:

  * [Click Here](https://nodejs.org/en/) to Download the Latest Nodejs Version.

## Install Latest Git Version:

  * [Click Here](https://git-scm.com/downloads) to Download the Latest Git Version.

## Configure Git:

  * Before Using Git, You have to Configure the Git username and email from which it should Commit the Changes, Which can be Done by:

    * *Set the Username (Replace Yours with the Example)*

    ```js
    > git config --global user.name "FIRST_NAME LAST_NAME"
    ```

    * *Set the Email (Replace Yours with the Example)*

    ```js
    > git config --global user.email "MY_NAME@example.com"
    ```  

## Install Heroku CLI:

  * Install the Latest Heroku CLI Version by Clicking Below:
    * [Windows - 64 bit](https://cli-assets.heroku.com/heroku-x64.exe)
    * [Windows - 32 bit](https://cli-assets.heroku.com/heroku-x86.exe)
    * For MacOs:
    ```js
    > brew tap heroku/brew && brew install heroku
    ```
    * For Linux:
    ```js
    > sudo snap install --classic heroku
    ```

    ***(or)***

    ```js
    > npm install -g heroku
    ```

## Get the Latest Package of Backend Server:

  * You have to Download the Latest Backend Server Zip from my [Repo](https://github.com/tks18/gindex-v4). You can find the Latest Releases of the Backend [Here](https://github.com/tks18/gindex-v4/releases). Backend Releases will be Tagged as *"backend-V.V.V"*

  * Current Latest Backend Version - [backend-v2.2.4](https://github.com/tks18/gindex-v4/releases/tag/backend-v2.2.4).

  * Download the Zip from the Assets.

## Extract the Zip and Initialize the Repo with git:

  * After Downloading the Zip, Extract the Zip to a Location. Open Terminal/cmd/powershell in that folder where You have Extracted.

  * Type the Following Commands:
    * Initialize the Folder with Git:

    ```js
    > git init
    ```

    * Add the Files for Staging Area:

    ```js
    > git add .
    ```

    * Commit those Changes:

    ```js
    > git commit -m "Upload Backend for Deployment"
    ```

## Login to Heroku CLI:

  * Every Commands below Should also be in the Same Folder.
  * After the Above Step, login in to Heroku:

  ```js
  > heroku login
  ```

## Create Heroku App:

  * Create a Heroku app in the Browser Logging into their Website.
  * Enter a unique app name when Prompted. This will come before herokuapp.com, `Example: https://sample.herokuapp.com`

## Deploy the Backend:

  * Go back to same Folder in which git was Initialized and open cmd/terminal/powershell.
  * Enter the Following Commands:
    * Set the Git for Your Heroku App (Replace with Your App name in the Command):

    ```js
    > heroku git:remote -a YOUR-APP-NAME
    ```

    * Use Git to Push the Backend to Heroku:

    ```js
    > git push heroku master
    ```

<br /><br />
***If You see the Build Process then You Have Successfully Deployed the Backend Code to Heroku. Next Step is to Configure Environment Variables. Go to Next Page for Configuring It.***


***[Go Back](https://github.com/tks18/gindex-v4/wiki/Setting-Things-Up)***<br>
***[Automatic Deployment of Backend Method](https://github.com/tks18/gindex-v4/wiki/Deploying-Backend---Method-%231)***<br>
***[Go to Next Page](https://github.com/tks18/gindex-v4/wiki/configuring-variables-for-backend)***
