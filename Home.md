Welcome to the eu.5ginfire.portal.api wiki!
# swagger-java-client

## Requirements

Building the API client library requires [Maven](https://maven.apache.org/) to be installed.

## Installation

To install the API client library to your local Maven repository, simply execute:

```shell
mvn install
```

To deploy it to a remote Maven repository instead, configure the settings of the repository and execute:

```shell
mvn deploy
```

Refer to the [official documentation](https://maven.apache.org/plugins/maven-deploy-plugin/usage.html) for more information.

### Maven users

Add this dependency to your project's POM:

```xml
<dependency>
    <groupId>io.swagger</groupId>
    <artifactId>swagger-java-client</artifactId>
    <version>1.0.0</version>
    <scope>compile</scope>
</dependency>
```

### Gradle users

Add this dependency to your project's build file:

```groovy
compile "io.swagger:swagger-java-client:1.0.0"
```

### Others

At first generate the JAR by executing:

    mvn package

Then manually install the following JARs:

* target/swagger-java-client-1.0.0.jar
* target/lib/*.jar

## Getting Started

Please follow the [installation](#installation) instruction and execute the following Java code:

```java

import io.swagger.client.*;
import io.swagger.client.auth.*;
import io.swagger.client.model.*;
import io.swagger.client.api.DefaultApi;

import java.io.File;
import java.util.*;

public class DefaultApiExample {

    public static void main(String[] args) {
        
        DefaultApi apiInstance = new DefaultApi();
        SubscribedResource body = new SubscribedResource(); // SubscribedResource | 
        try {
            apiInstance.addANewAnauthSubscribedResource(body);
        } catch (ApiException e) {
            System.err.println("Exception when calling DefaultApi#addANewAnauthSubscribedResource");
            e.printStackTrace();
        }
    }
}

```

## Documentation for API Endpoints

All URIs are relative to *https://localhost/5ginfireportal/services/api*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*DefaultApi* | [**addANewAnauthSubscribedResource**](docs/DefaultApi.md#addANewAnauthSubscribedResource) | **POST** /repo/registerresource | 
*DefaultApi* | [**addAppMetadata**](docs/DefaultApi.md#addAppMetadata) | **POST** /repo/admin/experiments | 
*DefaultApi* | [**addCategory**](docs/DefaultApi.md#addCategory) | **POST** /repo/admin/categories | 
*DefaultApi* | [**addDeployment**](docs/DefaultApi.md#addDeployment) | **POST** /repo/admin/deployments | 
*DefaultApi* | [**addExperimentOnBoardDescriptor**](docs/DefaultApi.md#addExperimentOnBoardDescriptor) | **POST** /repo/admin/experimentobds | 
*DefaultApi* | [**addMANOplatform**](docs/DefaultApi.md#addMANOplatform) | **POST** /repo/admin/manoplatforms | 
*DefaultApi* | [**addMANOprovider**](docs/DefaultApi.md#addMANOprovider) | **POST** /repo/admin/manoproviders | 
*DefaultApi* | [**addNewRegisterUser**](docs/DefaultApi.md#addNewRegisterUser) | **POST** /repo/register | 
*DefaultApi* | [**addSubscribedResource**](docs/DefaultApi.md#addSubscribedResource) | **POST** /repo/admin/subscribedresources | 
*DefaultApi* | [**addUser**](docs/DefaultApi.md#addUser) | **POST** /repo/admin/users | 
*DefaultApi* | [**addUserSession**](docs/DefaultApi.md#addUserSession) | **POST** /repo/sessions | 
*DefaultApi* | [**addVxFMetadata**](docs/DefaultApi.md#addVxFMetadata) | **POST** /repo/admin/vxfs | 
*DefaultApi* | [**addVxFOnBoardedDescriptor**](docs/DefaultApi.md#addVxFOnBoardedDescriptor) | **POST** /repo/admin/vxfobds | 
*DefaultApi* | [**deleteApp**](docs/DefaultApi.md#deleteApp) | **DELETE** /repo/admin/experiments/{appid} | 
*DefaultApi* | [**deleteCategory**](docs/DefaultApi.md#deleteCategory) | **DELETE** /repo/admin/categories/{catid} | 
*DefaultApi* | [**deleteDeployment**](docs/DefaultApi.md#deleteDeployment) | **DELETE** /repo/admin/deployments/{id} | 
*DefaultApi* | [**deleteExperimentOnBoardDescriptor**](docs/DefaultApi.md#deleteExperimentOnBoardDescriptor) | **DELETE** /repo/admin/experimentobds/{mpid} | 
*DefaultApi* | [**deleteMANOplatform**](docs/DefaultApi.md#deleteMANOplatform) | **DELETE** /repo/admin/manoplatforms/{mpid} | 
*DefaultApi* | [**deleteMANOprovider**](docs/DefaultApi.md#deleteMANOprovider) | **DELETE** /repo/admin/manoproviders/{mpid} | 
*DefaultApi* | [**deleteSubscribedResource**](docs/DefaultApi.md#deleteSubscribedResource) | **DELETE** /repo/admin/subscribedresources/{smId} | 
*DefaultApi* | [**deleteUser**](docs/DefaultApi.md#deleteUser) | **DELETE** /repo/admin/users/{userid} | 
*DefaultApi* | [**deleteVxF**](docs/DefaultApi.md#deleteVxF) | **DELETE** /repo/admin/vxfs/{vxfid} | 
*DefaultApi* | [**deleteVxFOnBoardedDescriptor**](docs/DefaultApi.md#deleteVxFOnBoardedDescriptor) | **DELETE** /repo/admin/vxfobds/{mpid} | 
*DefaultApi* | [**downloadVxFPackage**](docs/DefaultApi.md#downloadVxFPackage) | **GET** /repo/packages/{uuid}/{vxffile} | 
*DefaultApi* | [**getAdminAppMetadataByID**](docs/DefaultApi.md#getAdminAppMetadataByID) | **GET** /repo/admin/experiments/{appid} | 
*DefaultApi* | [**getAdminCategories**](docs/DefaultApi.md#getAdminCategories) | **GET** /repo/admin/categories | 
*DefaultApi* | [**getAdminCategoryById**](docs/DefaultApi.md#getAdminCategoryById) | **GET** /repo/admin/categories/{catid} | 
*DefaultApi* | [**getAdminMANOplatformById**](docs/DefaultApi.md#getAdminMANOplatformById) | **GET** /repo/admin/manoplatforms/{mpid} | 
*DefaultApi* | [**getAdminMANOplatforms**](docs/DefaultApi.md#getAdminMANOplatforms) | **GET** /repo/admin/manoplatforms | 
*DefaultApi* | [**getAdminMANOproviderById**](docs/DefaultApi.md#getAdminMANOproviderById) | **GET** /repo/admin/manoproviders/{mpid} | 
*DefaultApi* | [**getAdminMANOproviders**](docs/DefaultApi.md#getAdminMANOproviders) | **GET** /repo/admin/manoproviders | 
*DefaultApi* | [**getAdminVxFMetadataByID**](docs/DefaultApi.md#getAdminVxFMetadataByID) | **GET** /repo/admin/vxfs/{vxfid} | 
*DefaultApi* | [**getAllApps**](docs/DefaultApi.md#getAllApps) | **GET** /repo/experiments | 
*DefaultApi* | [**getAllAppsofUser**](docs/DefaultApi.md#getAllAppsofUser) | **GET** /repo/users/{userid}/experiments | 
*DefaultApi* | [**getAllDeploymentsofUser**](docs/DefaultApi.md#getAllDeploymentsofUser) | **GET** /repo/admin/deployments | 
*DefaultApi* | [**getAllVxFs**](docs/DefaultApi.md#getAllVxFs) | **GET** /repo/vxfs | 
*DefaultApi* | [**getAllVxFsofUser**](docs/DefaultApi.md#getAllVxFsofUser) | **GET** /repo/users/{userid}/vxfs | 
*DefaultApi* | [**getAppMetadataByID**](docs/DefaultApi.md#getAppMetadataByID) | **GET** /repo/experiments/{appid} | 
*DefaultApi* | [**getAppMetadataByUUID**](docs/DefaultApi.md#getAppMetadataByUUID) | **GET** /repo/experiments/uuid/{uuid} | 
*DefaultApi* | [**getAppofUser**](docs/DefaultApi.md#getAppofUser) | **GET** /repo/users/{userid}/experiments/{appid} | 
*DefaultApi* | [**getApps**](docs/DefaultApi.md#getApps) | **GET** /repo/admin/experiments | 
*DefaultApi* | [**getCLOUDServiceCatalogComputeEndpoints**](docs/DefaultApi.md#getCLOUDServiceCatalogComputeEndpoints) | **GET** /repo/cloud/computeendpoints | 
*DefaultApi* | [**getCLOUDServiceComputeServers**](docs/DefaultApi.md#getCLOUDServiceComputeServers) | **GET** /repo/cloud/servers | 
*DefaultApi* | [**getCategories**](docs/DefaultApi.md#getCategories) | **GET** /repo/categories | 
*DefaultApi* | [**getCategoryById**](docs/DefaultApi.md#getCategoryById) | **GET** /repo/categories/{catid} | 
*DefaultApi* | [**getDeploymentById**](docs/DefaultApi.md#getDeploymentById) | **GET** /repo/admin/deployments/{id} | 
*DefaultApi* | [**getEntityImage**](docs/DefaultApi.md#getEntityImage) | **GET** /repo/images/{uuid}/{imgfile} | 
*DefaultApi* | [**getExperimentOnBoardDescriptorById**](docs/DefaultApi.md#getExperimentOnBoardDescriptorById) | **GET** /repo/admin/experimentobds/{mpid} | 
*DefaultApi* | [**getExperimentOnBoardDescriptorByIdCheckMANOProvider**](docs/DefaultApi.md#getExperimentOnBoardDescriptorByIdCheckMANOProvider) | **GET** /repo/admin/experimentobds/{mpid}/status | 
*DefaultApi* | [**getExperimentOnBoardDescriptors**](docs/DefaultApi.md#getExperimentOnBoardDescriptors) | **GET** /repo/admin/experimentobds | 
*DefaultApi* | [**getMANOplatformById**](docs/DefaultApi.md#getMANOplatformById) | **GET** /repo/manoplatforms/{mpid} | 
*DefaultApi* | [**getMANOplatforms**](docs/DefaultApi.md#getMANOplatforms) | **GET** /repo/manoplatforms | 
*DefaultApi* | [**getOSMNSDMetadata**](docs/DefaultApi.md#getOSMNSDMetadata) | **GET** /repo/manoprovider/{mpid}/nsds | 
*DefaultApi* | [**getOSMNSDMetadataByKOSMMANOID**](docs/DefaultApi.md#getOSMNSDMetadataByKOSMMANOID) | **GET** /repo/manoprovider/{mpid}/nsds/{nsdid} | 
*DefaultApi* | [**getOSMVNFMetadata**](docs/DefaultApi.md#getOSMVNFMetadata) | **GET** /repo/manoprovider/{mpid}/vnfds | 
*DefaultApi* | [**getOSMVNFMetadataByKOSMMANOID**](docs/DefaultApi.md#getOSMVNFMetadataByKOSMMANOID) | **GET** /repo/manoprovider/{mpid}/vnfds/{vxfid} | 
*DefaultApi* | [**getProperties**](docs/DefaultApi.md#getProperties) | **GET** /repo/admin/properties | 
*DefaultApi* | [**getPropertyById**](docs/DefaultApi.md#getPropertyById) | **GET** /repo/admin/properties/{propid} | 
*DefaultApi* | [**getSubscribedResourceById**](docs/DefaultApi.md#getSubscribedResourceById) | **GET** /repo/admin/subscribedresources/{smId} | 
*DefaultApi* | [**getSubscribedResources**](docs/DefaultApi.md#getSubscribedResources) | **GET** /repo/admin/subscribedresources | 
*DefaultApi* | [**getUserById**](docs/DefaultApi.md#getUserById) | **GET** /repo/admin/users/{userid} | 
*DefaultApi* | [**getUserSessions**](docs/DefaultApi.md#getUserSessions) | **GET** /repo/sessions | 
*DefaultApi* | [**getUsers**](docs/DefaultApi.md#getUsers) | **GET** /repo/admin/users | 
*DefaultApi* | [**getVxFMetadataByID**](docs/DefaultApi.md#getVxFMetadataByID) | **GET** /repo/vxfs/{vxfid} | 
*DefaultApi* | [**getVxFMetadataByUUID**](docs/DefaultApi.md#getVxFMetadataByUUID) | **GET** /repo/vxfs/uuid/{uuid} | 
*DefaultApi* | [**getVxFOnBoardedDescriptorById**](docs/DefaultApi.md#getVxFOnBoardedDescriptorById) | **GET** /repo/admin/vxfobds/{mpid} | 
*DefaultApi* | [**getVxFOnBoardedDescriptorByIdCheckMANOProvider**](docs/DefaultApi.md#getVxFOnBoardedDescriptorByIdCheckMANOProvider) | **GET** /repo/admin/vxfobds/{mpid}/status | 
*DefaultApi* | [**getVxFOnBoardedDescriptors**](docs/DefaultApi.md#getVxFOnBoardedDescriptors) | **GET** /repo/admin/vxfobds | 
*DefaultApi* | [**getVxFofUser**](docs/DefaultApi.md#getVxFofUser) | **GET** /repo/users/{userid}/vxfs/{vxfid} | 
*DefaultApi* | [**getVxFs**](docs/DefaultApi.md#getVxFs) | **GET** /repo/admin/vxfs | 
*DefaultApi* | [**logoutUser**](docs/DefaultApi.md#logoutUser) | **GET** /repo/sessions/logout | 
*DefaultApi* | [**oauth2Sessions**](docs/DefaultApi.md#oauth2Sessions) | **GET** /repo/oauth2 | 
*DefaultApi* | [**oauth2login**](docs/DefaultApi.md#oauth2login) | **GET** /repo/oauth2/login | 
*DefaultApi* | [**offBoardDescriptor**](docs/DefaultApi.md#offBoardDescriptor) | **PUT** /repo/admin/vxfobds/{mpid}/offboard | 
*DefaultApi* | [**offBoardExperimentDescriptor**](docs/DefaultApi.md#offBoardExperimentDescriptor) | **PUT** /repo/admin/experimentobds/{mpid}/offboard | 
*DefaultApi* | [**onBoardDescriptor**](docs/DefaultApi.md#onBoardDescriptor) | **PUT** /repo/admin/vxfobds/{mpid}/onboard | 
*DefaultApi* | [**onExperimentBoardDescriptor**](docs/DefaultApi.md#onExperimentBoardDescriptor) | **PUT** /repo/admin/experimentobds/{mpid}/onboard | 
*DefaultApi* | [**updateAppMetadata**](docs/DefaultApi.md#updateAppMetadata) | **PUT** /repo/admin/experiments/{aid} | 
*DefaultApi* | [**updateCategory**](docs/DefaultApi.md#updateCategory) | **PUT** /repo/admin/categories/{catid} | 
*DefaultApi* | [**updateDeployment**](docs/DefaultApi.md#updateDeployment) | **PUT** /repo/admin/deployments/{id} | 
*DefaultApi* | [**updateExperimentOnBoardDescriptor**](docs/DefaultApi.md#updateExperimentOnBoardDescriptor) | **PUT** /repo/admin/experimentobds/{mpid} | 
*DefaultApi* | [**updateMANOplatform**](docs/DefaultApi.md#updateMANOplatform) | **PUT** /repo/admin/manoplatforms/{mpid} | 
*DefaultApi* | [**updateMANOprovider**](docs/DefaultApi.md#updateMANOprovider) | **PUT** /repo/admin/manoproviders/{mpid} | 
*DefaultApi* | [**updateProperty**](docs/DefaultApi.md#updateProperty) | **PUT** /repo/admin/properties/{propid} | 
*DefaultApi* | [**updateSubscribedResource**](docs/DefaultApi.md#updateSubscribedResource) | **PUT** /repo/admin/subscribedresources/{smId} | 
*DefaultApi* | [**updateUserInfo**](docs/DefaultApi.md#updateUserInfo) | **PUT** /repo/admin/users/{userid} | 
*DefaultApi* | [**updateVxFMetadata**](docs/DefaultApi.md#updateVxFMetadata) | **PUT** /repo/admin/vxfs/{bid} | 
*DefaultApi* | [**updateVxFOnBoardedDescriptor**](docs/DefaultApi.md#updateVxFOnBoardedDescriptor) | **PUT** /repo/admin/vxfobds/{mpid} | 


## Documentation for Models

 - [Attachment](docs/Attachment.md)
 - [Category](docs/Category.md)
 - [CommandInfo](docs/CommandInfo.md)
 - [ContentDisposition](docs/ContentDisposition.md)
 - [DataFlavor](docs/DataFlavor.md)
 - [DataHandler](docs/DataHandler.md)
 - [DataSource](docs/DataSource.md)
 - [DeploymentDescriptor](docs/DeploymentDescriptor.md)
 - [ExperimentMetadata](docs/ExperimentMetadata.md)
 - [ExperimentOnBoardDescriptor](docs/ExperimentOnBoardDescriptor.md)
 - [InputStream](docs/InputStream.md)
 - [MANOplatform](docs/MANOplatform.md)
 - [MANOprovider](docs/MANOprovider.md)
 - [MediaType](docs/MediaType.md)
 - [OAuthClientManager](docs/OAuthClientManager.md)
 - [OAuthUser](docs/OAuthUser.md)
 - [OutputStream](docs/OutputStream.md)
 - [PortalJpaController](docs/PortalJpaController.md)
 - [PortalProperty](docs/PortalProperty.md)
 - [PortalRepository](docs/PortalRepository.md)
 - [PortalUser](docs/PortalUser.md)
 - [Product](docs/Product.md)
 - [ProductExtensionItem](docs/ProductExtensionItem.md)
 - [SubscribedResource](docs/SubscribedResource.md)
 - [UserSession](docs/UserSession.md)
 - [VxFMetadata](docs/VxFMetadata.md)
 - [VxFOnBoardedDescriptor](docs/VxFOnBoardedDescriptor.md)


## Documentation for Authorization

All endpoints do not require authorization.
Authentication schemes defined for the API:

## Recommendation

It's recommended to create an instance of `ApiClient` per thread in a multithreaded environment to avoid any potential issues.

## Author



