## Running Guide
1. Build the angular project
2. Start running the 3 backend applications
3. Open `localhost:8080` in your browser
4. Develop the angular app while having it live on your browser

### How to build the angular project
To run, open the directory `agency-portal-v2/agency-portal`, open a terminal and type

`ng build --output-path "~~~~~yourpath~~~~~~~\agency-portal-v2\ZuulServiceNew\src\main\resources\static" --watch`

The `--watch` automatically builds the angular app everytime there are changes to the angular files. This command places the angular files in the zuul app, and Zuul app runs it later.


### How to start to run the 3 backend applications
1. Open eclipse
2. Import the 3 maven projects (ClaimantServiceNew, SurveyServiceNew, ZuulServiceNew)
3. To run the __claimant service app__
   1. Choose ClaimantServiceNew
   2. Right click, press build as a maven project
   3. Right click, press run as Java application (ClaimantServiceNewApplication)
   4. You may view the apis for this at `localhost:8082/swagger-ui.html`
   5. Note that this app runs at `localhost:8082`
4. To run the __survey service app__
   1. Choose SurveyServiceNew
   2. Right click, press build as a maven project
   3. Right click, press run as Java application (SurveyServiceNewApplication)
   4. You may view the apis for this at `localhost:8081/swagger-ui.html`
   5. Note that this app runs at `localhost:8081`
5. To run the __zuul service app__ !! important to build angular first
   1. Choose ZuulServiceNew
   2. Right click, press build as a maven project
   3. Right click, press run as Java application (ZuulServiceNewApplication)
   4. Note that this app runs at `localhost:8080`

### Developing the angular app
1. Save the changes made in angular
2. Run the build functions `ng build --output-path "~~~~~yourpath~~~~~~~\agency-portal-v2\ZuulServiceNew\src\main\resources\static" --watch`
3. Note ZuulServiceNew should already be running or else you do not need to do the following steps
4. In eclipse, rigth click the __ZuulServiceNew__ press refresh or press _F5_
5. Refresh the URL in the browser