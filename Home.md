ResourceSharer - an Android app, built in AndroidStudio 0.8.6. The latest version should be ok. Application for 4.0 and higher Android. Tested on Genymotion and Asus Zenfone5. No special things for build and install.

ResourceSharerHeroku - hosted on Heroku node.js server. All required things are installed on heroku remote server. To install locally:
npm install
bower update


Server dashboard on Heroku:

https://dashboard.heroku.com/apps/resource-sharer-server/resources

Server itself:
https://resource-sharer-server.herokuapp.com/

Database is a remote MongoDB (MongoLab). For connection:
mongodb://<dbuser>:<dbpassword>@ds062097.mongolab.com:62097/resource-sharer-statistics
