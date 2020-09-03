Welcome to the Maersk_Assesment wiki!

**Q1)** 
1) The build should trigger as soon as anyone in the dev team checks in code to master branch.
Ans: In order to set automatic build trigger on master branch In **CI pipeline have to enable continuous integration trigger for master branch**.  

2) There will be test projects which will create and maintained in the solution along the Web and API. The trigger should build all the 3 projects - Web, API and test.
   The build should not be successful if any test fails.
Ans: Build definition contain **nuget restore plugin** to restore dependency and **visual studio ms build** plugin to build the project we have to provide path of sln file to build all three projects,we have to use VS test for unit test execution for this we have to provide test file dll path in **VS test plugin** if all test cases passed then this build will passed otherwise it will fail the build we can integrate sonarqube for unit test coverage. 

3) The deployment of code and artifacts should be automated to Dev environment.
Ans: In order to automate deployment we have to **enable continuous deployment trigger** and Build branch filters as master branch so whenever build artifact available from master branch CD pipeline will get create automatically.  

4) Upon successful deployment to the Dev environment, deployment should be easily promoted to QA and Prod through automated process.
Ans: we have to set up trigger of Dev env to QA env and QA env to Prod env. 

5) The deployments to QA and Prod should be enabled with Approvals from approvers only.
Ans: we have to set **pre deployment approval** condition for QA & Prod env. 