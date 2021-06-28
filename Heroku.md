This guide is for hosting an allhands server as a publicly-accessible Heroku cloud app. This is in fact how the Public Host option in the allhands client works, but this guide will allow you to host your own. 

## Requirements

This guide assumes you have some basic understanding of working with a command line interface; if not, try following [this guide first, thanks!](https://launchschool.com/books/command_line/read/introduction)

A Heroku account (The free developer plan is more than sufficient): https://signup.heroku.com/

Heroku CLI: https://devcenter.heroku.com/articles/heroku-cli

Git CLI: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

Nodejs: https://nodejs.org/en/download/

The allhands client installed as a global nodejs package. Follow this guide to install: https://github.com/michaelpalumbo/allhands#readme

## Setup

1. Download the latest release of the allhands server from here (just the zip file): https://github.com/michaelpalumbo/allhands-server/releases
2. Unzip the downloaded file, then open a new terminal window, and change into the server directory. ```cd /full/path/to/the/allhands-server/folder```
3. Install dependencies ```npm install```
4. Run the server locally ```npm start``` It should print the following text (ignore the version number) 
```shell
> allhands-server@0.0.1 start /Users/michaelpalumbo/allhands-server
> node server.js
```

5. Open a second terminal window, and run the allhands client ```allhands``` enter your name, and for the server type, choose the 'localhost' option. Choose the default options for the rest of the prompts. Once connected check the terminal window with the server and you should see your client connected. 
6. Exit the allhands client app by typing *ctrl-c* 
7. Exit out of the allhands-server by typing *ctrl-c*. 
8. Open the Heroku app dashboard at https://dashboard.heroku.com/apps
9. Create a new app by clicking the *New* button and selecting *Create new app*
10. Give it a unique name, and write this down somewhere handy. 
11. Go back to the terminal window where you ran the all-hands server, and log in to the Heroku CLI ```heroku login``` this will take you to a web page to authorize. Once signed in, return to the Terminal
12. Add your Heroku app to the allhands-server by typing ```heroku git:remote -a nameOfYourApp``` which should return the following response ```set git remote heroku to https://git.heroku.com/nameOfYourApp.git```
13. Deploy the allhands-server to your heroku app ```git push heroku main```
14. Once the deployment is finished, observe the app's state by running the cloud app log ```heroku logs --tail``` keep this running and move to step 15.
15. Open the other Terminal window where you ran the allhands client, and run it again ```allhands```
16. Enter your name, and this time when prompted for the server type, select the *Cloud* option, and enter your app's url ```nameOfYourApp.herokuapp.com```
17. Proceed with default settings for everything else. 
18. It should take up to 20 seconds for allhands to connect to your cloud server, so watch the log for any warnings or errors. 
19. The free tier of heroku forces apps to sleep that have no activity after 30 minutes. When this happens, it will take the client ~20 seconds to connect to the server because the app has to wake up. Once awake, any other allhands client will typically connect in under a second. 

Any problems, bugs, etc, please copy the terminal output and paste it in a new issue in this repo, do that [here](https://github.com/michaelpalumbo/allhands-server/issues/new)