# Hello!
Here is how to set up this bot with Heroku, how it's intended to be hosted.
***
1. First step is to go to [Heroku](https://heroku.com) and make an account.
2. Install [Git](https://git-scm.com/) if you haven't already.
3. In git bash, run "git clone https://github.com/Jayma1322/jub.git" (if you have already cloned the repo, you should probably do git pull to ensure you got the latest and greatest version)
4. Make a github repository, and commit and push to this repository.
5. In heroku, make a new app. Name it whatever you want.
6. In Deploy, select github. Type your repository name from earlier. Select your main branch, click deploy, and enable auto deploys.
7. Almost there! Next go to settings, apply the "node.js" buildpack, created by "Heroku". Go to Config Vars, select Reveal, and add a config var named "token". Set the value to your bot token.
8. Select the drop down menu called "More", and click restart all dynos. If everything is working properly, the bot should come online. Enjoy :)