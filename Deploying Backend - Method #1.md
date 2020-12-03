***Deploying Backend - Method 1***: *Deploy the Backend Using my CLI Tool which Automatically Deploys to Your Heroku Account with all the Work Done including the Environment Variables.*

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

## Install the G-Index CLI Tool from Command Line:

  * Open Cmd or Terminal as the Case maybe and Type the following

  ```js
  > npm i -g gindex-cli-tool
  ```

  * After Installing the Package, Enter the Following to Initialize the Tool and Check for all the Pre-requisites

  ```js
  > gdployer init
  ```

  * After Performing all the Checks it give a Success Output.
  * Type in the Following to Login to Heroku Account from the CLI.

  ```js
  > heroku login
  ```

## Deploy the Backend:


  * Type in the Following to Start Deployment Process.

  ```js
  > gdployer deploy
  ```

  * Follow the On-screen Instructions to Deploy the Backend.
  * Enter a unique app name when Prompted. This will come before herokuapp.com, `Example: https://sample.herokuapp.com`
  * [Click here for Help Related to All the Environment Variables that needs to be setted up.](https://github.com/tks18/gindex-v4/wiki/backend-envirnment-variables).

<br /><br />
***If You see the Build Process then You Have Successfully Deployed the Backend Code to Heroku. Next Step is to Configure Environment Variables. Go to Next Page for Configuring It.***

  ***[Go Back](https://github.com/tks18/gindex-v4/wiki/Setting-Things-Up)***<br>
  ***[Manual Deployment of Backend](https://github.com/tks18/gindex-v4/wiki/Deploying-Backend---Method-%232)***<br>
  ***[Go to Next Page](https://github.com/tks18/gindex-v4/wiki/configuring-variables-for-backend)***
