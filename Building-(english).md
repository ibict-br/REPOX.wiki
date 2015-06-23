###Building Repox###
- - -
Repox is a maven project and can be easily build by building the root project where the parent pom is.  
Before building make sure your configuration is updated, please check the configuration page.  
The command to build it is:

&nbsp;&nbsp;&nbsp;&nbsp; `clean install -Pproduction`  

Please check how to configure the configuration files in the corresponding page, before building.  
If the Swagger UI is going to be used, please check the Swagger wikipage for how to set it up. 
Make sure the `web.xml` of the sub-module `repox-gui` is also updated. 

####Profiles  
Repox has several profiles, used for building, generation of files or integrating configurations.

1. `production`

    This is the profile that should be used when everything is in place and the resources of the `repox-resources` project are updated.  
    Always run this profile when a project is ready to run outside of an IDE.  
    <b>!Caution:</b> Deletes specific resources that are bound in the `src/main/resources` and then generates the build. The resources that are being deleted are resources that were  
    previously generated on demand when there was the need to run a module as a standalone or in an IDE(e.g. testing the REST API module). So if you haven't used any module as a standalone before, do not worry.

2. `copy-resources`

    Maven profile that generates copies of specific configuration files from the repox-resources project to the maven `src/main/resources`.  
    &nbsp;&nbsp;&nbsp;&nbsp; `process-resources -Pcopy-resources`  
    This profile is bound to the `process-resources` phase of maven so its sufficient to run the maven build until this phase to get the resources(In some IDE's a refresh of the project is needed, so if you are building through an IDE please refresh after the copying has been completed).  
    The resources that are being generated are resources that are required on demand when there is the need to run a module as a standalone or in an IDE(e.g. testing the REST API module, or the OAI server).  
    After copying the `copy-resources` profile is run and after a refresh of the project is made(in the case of building through an IDE) then run a normal build without a profile `clean package` to generate the .war file of the standalone application.

3. `generate-doc`

    Repox uses swagger 2.0 for documenting the REST API of `repox-server-rest-jersey`. 
    This profile is bound to the `generate-resources`.  
    &nbsp;&nbsp;&nbsp;&nbsp; `generate-resources -Pgenerate-doc`  
It is used only for the `repox-server-rest-jersey` module to generate the Swagger documentation of the REST API in .json files and will generate them for you under `src/main/webapp/doc/`. The applicable url and document locations can be edited in the `pom.xml` of the module.
    Repox uses Server integration that dynamically provides JSON at runtime so this profile is only used if someone wants for some reason to generate and extract .json documentation files separately.