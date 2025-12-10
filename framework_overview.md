High-Level Architecture


api/  - contains the api endpoints, json files for data and schema validation. The api will serve both api and mobile. 

mobile/ - this module relates to mobile folders, I would include, inside of it:

            page objects folder - containing the represetantion in-class of every page that the test automation will interact with 
            test folder - the tests themselves , using the classes created on page object folder + test case description

web/ - for this module, I would add similar structure to the mobile folder above, but in this case, related to the web application.             
-----

What should be included in core/: for this module, it will concentrate what servers and what is common for both mobile and web, including:
            config - framework specific related configuration, as for example browser capabilities and different settings for different execution types. I would also define here what ios/android versions it would support, browser types and etc.
            drivers - depending on the framework, webdriver config, chromedriver config and appium settings. In the case of XCUI/Espresso, I would also include their configs.
            utils - common functions used across the project 
            logger - logger library defininition and formatting settings 

------
Whether you would use a Gradle multi-module setup or a single repository, and why:

R: I would go for Grade multi-module setup as a way to add flexibility to the project, helping on maintaining different code version (separating dependencies between web and mobile sides)


-----------------------------------------------------------
API Testing (Kotlin + RestAssured / Ktor / OkHttp) –

How you would model requests/responses
R:Requests would be set in a generic way, so expected http code and responses would be passes as a param, increasing code reusabilty 


How you would reuse a shared API client
R: Auth token would be retrieved at test setup and passed on to the api module, containing the classes with stored requests. Both payload and query params would be passed as needed according to the test requirements. 

How you would handle environments (e.g., env.yaml file)
R:There should be a local .env file for local development only, it shoudl be added .gitignore , so not versioned. As for CI needs, github secrects would be used to retrieve env values needed. 
----------------------------------------------
Mobile Automation (Kotlin + Appium)

Structure based on a Screen Object Model
R: Similiar to page object, each screen is represented by a class, in which one, attributes are mapped with a reference to the element that the test aplication will interact with 


How capabilities would be managed
R: Capabilities would be set on config module. The application can either have a default browser, or have that option getting passed as a param 


Parallel execution on 2–3 simulated devices
R: I would use a tool like browserstack or lambdatest to handle a paralel execution on different cloud devices and browsers

----------------------------------------------
5. Configuration, Execution, and Environments 

A single configuration file (config.yaml)
R: Config.yaml may contain defined settings required by the framework, for example, chrome capabilities, defining screensize, cookie/storage allocation flags and many other definitions


How to pass environment parameters (e.g., --env=staging)
R:  If it is javascript, on package json the --env flag can be passed, so in the script sections, that is taken to a "export LOCAL_VAR=Value". On ci, github secrets are set so env vars are straight passed to the application



How to separate executions by suite: api, web, mobile
R: There are different ways, one is to set custom flags on top of each scenario, another one is to define the flag "--suite" to define which set of tests you want to execute. 
On package json , different scripts entry can be set for customizable "npm run"


----------------------------------------------
CI/CD (Simple Pipeline) 

How suites run in a pipeline
R: Using github actions as an example, inside workflows folder a .yaml is created defining the jobs that will be executed, env configs and env vars to be passed . Also, post-step definition (sending data to slack/datadog for example)

Use of matrix execution (API + Web + Mobile in parallel)
R: Each API, WEB and Mobile would have a separated yaml for it definitions. Also, each job should be triggered in case the corresponding files, inside the module, are modified. 

Which reporter you would use (Allure / JUnit XML)
R:I would fo got Junit XML as this is more supported by different tools, like akamai cloud tests, blazemeter, sonar and many others. 

--------------------------
7. Mini-Diagram


/project name
   .github/workflows/
      mobile_ci.yaml
      web.yaml
  .gitignore
  .package.json
      /core/config.yaml
      /api
        /data/get_name_api.json
        /schema/invalid_name.json
      /web
         pageObjects/
             Home.ts
             Dasboard.ts
             Card.ts
         tests/
            e2e_web_login_flow.ts
      /mobile/
         pageObjects/
             Home.ts
             Dasboard.ts
             Card.ts
         tests/
              e2e_mobile_login_flow.ts
      /utils/util.ts





