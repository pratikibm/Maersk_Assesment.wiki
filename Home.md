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

=================================================================================================

**Q2)**

1) What are different artifacts you need to create - name of the artifacts and its purpose
Ans: 
Artifacts: **azuredeploy.json , parameter.json**

azuredeploy.json contend as below  
$**schema** : specify the location of the JSON schema file. the location file describe the properties that are available within a template.
**contentVersion**: Specifies the version of template
**resources**: Contains the resources you want to deploy or update.
**Parameter**: to make template reusable we can use parameter and can take parameter value as input.
**Variables**: Simplifies template by enabling you to write an expression once and reuse it throughout the template. 
**Output**: outputs to return values from the template like virtual machine name etc.
we can have parameter in same json file or can have separate parameter.json file. 

2) List the tools you will to create and store the ARM templates.
 Can use VS Code, visual studio as IDE for ARM template. 
 Source control repository: Azure Git repo
 Azure DevOps for CICD of ARM template deployment 
 Storage account if using link template. 

3) Explain the process and steps to create automated deployment pipeline. 
  steps:
   1.set up Azure git repo in Azure DevOps project and push ARM template artifact azuredeploy.json & parameter.json
   2.CI pipeline will save artifact to azure DevOps storage 
   3. CD pipeline contains ARM template deployment plugin in which have to pass path of azuredeploy.json template & parameter file if we have that.Also need to provide subscription resource group name in which deployment need to perform. 


  
4) Create a sample ARM template you will use to deploy a Windows VM of any size.
https://github.com/pratikibm/Maersk_Assesment.git  check code on repo.

5) Explain how will you access the password stored in Key Vault and use it as Admin Password in the VM ARM template.
by passing adminPassword as parameter:
"adminPassword": {
    "reference": {
        "keyVault": {
        "id": "/subscriptions/<SubscriptionID>/resourceGroups/mykeyvaultdeploymentrg/providers/Microsoft.KeyVault/vaults/<KeyVaultName>"
        },
        "secretName": "vmAdminPassword"
    }
}

==============================================================================
1) The middle layer should be implemented as Microservices using Azure AKS
2) The middle layer API should be deployed as containerized application images
3) The container images will use Azure Container Repository (ACR) as the private image repository
4) The CI/CD pipelines for microservices should be implemented using Azure DevOps services.
5) The Azure DevOps should be able to access ACR and download the container images for microservices deployment
6) The image should be deployed as templates such as <image_name>:<build_id>

Explain the DevOps configuration and steps in detail for above requirements

**steps**:
1) In CI pipeline we have to create docker container image when there is new commit in respective branch. 
2) create ACR service connection so pipeline can connect to registry and can push pull images. 
3) Build steps 
  1. Build image (have to provide tag while building image **Build.BuildId** 
  2. Push image to ACR 
4) CD pipeline
  1. Kubernetes plugin should use for deployment and image pushed in last step will be use for AKS deployment. 

 
