###Repox Setup###
- - -
This will provide you with the steps needed to effectively retrieve, build and deploy repox.

1. Download and install tomcat
3. Install a mysql database
4. Add a simple mysql schema
5. Create a user with password and give it access to the above schema
6. Clone Repox from github
7. Open the `configuration.properties` in `repox-resources` module at `/src/main/resources`
8. Edit your database information in the `configuration.properties`  
9. Edit the Directory paths inside the `configuration.properties` and make sure these directories are writable from tomcat
10. Edit your repox administrator email information
11. Build the root module `repox-system` with the maven command `clean install -Pproduction`
12. Copy the generated `.war` file from the target directory in the module `repox-gui` to your tomcat `webapps` directory
13. Start tomcat
14. Enter your Url in a browser `http://yourhost:yourport/repox-war-name/`
