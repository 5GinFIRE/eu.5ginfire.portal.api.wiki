# DefaultApi

All URIs are relative to *https://localhost/5ginfireportal/services/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**addANewAnauthSubscribedResource**](DefaultApi.md#addANewAnauthSubscribedResource) | **POST** /repo/registerresource | 
[**addAppMetadata**](DefaultApi.md#addAppMetadata) | **POST** /repo/admin/experiments | 
[**addCategory**](DefaultApi.md#addCategory) | **POST** /repo/admin/categories | 
[**addDeployment**](DefaultApi.md#addDeployment) | **POST** /repo/admin/deployments | 
[**addExperimentOnBoardDescriptor**](DefaultApi.md#addExperimentOnBoardDescriptor) | **POST** /repo/admin/experimentobds | 
[**addMANOplatform**](DefaultApi.md#addMANOplatform) | **POST** /repo/admin/manoplatforms | 
[**addMANOprovider**](DefaultApi.md#addMANOprovider) | **POST** /repo/admin/manoproviders | 
[**addNewRegisterUser**](DefaultApi.md#addNewRegisterUser) | **POST** /repo/register | 
[**addSubscribedResource**](DefaultApi.md#addSubscribedResource) | **POST** /repo/admin/subscribedresources | 
[**addUser**](DefaultApi.md#addUser) | **POST** /repo/admin/users | 
[**addUserSession**](DefaultApi.md#addUserSession) | **POST** /repo/sessions | 
[**addVxFMetadata**](DefaultApi.md#addVxFMetadata) | **POST** /repo/admin/vxfs | 
[**addVxFOnBoardedDescriptor**](DefaultApi.md#addVxFOnBoardedDescriptor) | **POST** /repo/admin/vxfobds | 
[**deleteApp**](DefaultApi.md#deleteApp) | **DELETE** /repo/admin/experiments/{appid} | 
[**deleteCategory**](DefaultApi.md#deleteCategory) | **DELETE** /repo/admin/categories/{catid} | 
[**deleteDeployment**](DefaultApi.md#deleteDeployment) | **DELETE** /repo/admin/deployments/{id} | 
[**deleteExperimentOnBoardDescriptor**](DefaultApi.md#deleteExperimentOnBoardDescriptor) | **DELETE** /repo/admin/experimentobds/{mpid} | 
[**deleteMANOplatform**](DefaultApi.md#deleteMANOplatform) | **DELETE** /repo/admin/manoplatforms/{mpid} | 
[**deleteMANOprovider**](DefaultApi.md#deleteMANOprovider) | **DELETE** /repo/admin/manoproviders/{mpid} | 
[**deleteSubscribedResource**](DefaultApi.md#deleteSubscribedResource) | **DELETE** /repo/admin/subscribedresources/{smId} | 
[**deleteUser**](DefaultApi.md#deleteUser) | **DELETE** /repo/admin/users/{userid} | 
[**deleteVxF**](DefaultApi.md#deleteVxF) | **DELETE** /repo/admin/vxfs/{vxfid} | 
[**deleteVxFOnBoardedDescriptor**](DefaultApi.md#deleteVxFOnBoardedDescriptor) | **DELETE** /repo/admin/vxfobds/{mpid} | 
[**downloadVxFPackage**](DefaultApi.md#downloadVxFPackage) | **GET** /repo/packages/{uuid}/{vxffile} | 
[**getAdminAppMetadataByID**](DefaultApi.md#getAdminAppMetadataByID) | **GET** /repo/admin/experiments/{appid} | 
[**getAdminCategories**](DefaultApi.md#getAdminCategories) | **GET** /repo/admin/categories | 
[**getAdminCategoryById**](DefaultApi.md#getAdminCategoryById) | **GET** /repo/admin/categories/{catid} | 
[**getAdminMANOplatformById**](DefaultApi.md#getAdminMANOplatformById) | **GET** /repo/admin/manoplatforms/{mpid} | 
[**getAdminMANOplatforms**](DefaultApi.md#getAdminMANOplatforms) | **GET** /repo/admin/manoplatforms | 
[**getAdminMANOproviderById**](DefaultApi.md#getAdminMANOproviderById) | **GET** /repo/admin/manoproviders/{mpid} | 
[**getAdminMANOproviders**](DefaultApi.md#getAdminMANOproviders) | **GET** /repo/admin/manoproviders | 
[**getAdminVxFMetadataByID**](DefaultApi.md#getAdminVxFMetadataByID) | **GET** /repo/admin/vxfs/{vxfid} | 
[**getAllApps**](DefaultApi.md#getAllApps) | **GET** /repo/experiments | 
[**getAllAppsofUser**](DefaultApi.md#getAllAppsofUser) | **GET** /repo/users/{userid}/experiments | 
[**getAllDeploymentsofUser**](DefaultApi.md#getAllDeploymentsofUser) | **GET** /repo/admin/deployments | 
[**getAllVxFs**](DefaultApi.md#getAllVxFs) | **GET** /repo/vxfs | 
[**getAllVxFsofUser**](DefaultApi.md#getAllVxFsofUser) | **GET** /repo/users/{userid}/vxfs | 
[**getAppMetadataByID**](DefaultApi.md#getAppMetadataByID) | **GET** /repo/experiments/{appid} | 
[**getAppMetadataByUUID**](DefaultApi.md#getAppMetadataByUUID) | **GET** /repo/experiments/uuid/{uuid} | 
[**getAppofUser**](DefaultApi.md#getAppofUser) | **GET** /repo/users/{userid}/experiments/{appid} | 
[**getApps**](DefaultApi.md#getApps) | **GET** /repo/admin/experiments | 
[**getCLOUDServiceCatalogComputeEndpoints**](DefaultApi.md#getCLOUDServiceCatalogComputeEndpoints) | **GET** /repo/cloud/computeendpoints | 
[**getCLOUDServiceComputeServers**](DefaultApi.md#getCLOUDServiceComputeServers) | **GET** /repo/cloud/servers | 
[**getCategories**](DefaultApi.md#getCategories) | **GET** /repo/categories | 
[**getCategoryById**](DefaultApi.md#getCategoryById) | **GET** /repo/categories/{catid} | 
[**getDeploymentById**](DefaultApi.md#getDeploymentById) | **GET** /repo/admin/deployments/{id} | 
[**getEntityImage**](DefaultApi.md#getEntityImage) | **GET** /repo/images/{uuid}/{imgfile} | 
[**getExperimentOnBoardDescriptorById**](DefaultApi.md#getExperimentOnBoardDescriptorById) | **GET** /repo/admin/experimentobds/{mpid} | 
[**getExperimentOnBoardDescriptorByIdCheckMANOProvider**](DefaultApi.md#getExperimentOnBoardDescriptorByIdCheckMANOProvider) | **GET** /repo/admin/experimentobds/{mpid}/status | 
[**getExperimentOnBoardDescriptors**](DefaultApi.md#getExperimentOnBoardDescriptors) | **GET** /repo/admin/experimentobds | 
[**getMANOplatformById**](DefaultApi.md#getMANOplatformById) | **GET** /repo/manoplatforms/{mpid} | 
[**getMANOplatforms**](DefaultApi.md#getMANOplatforms) | **GET** /repo/manoplatforms | 
[**getOSMNSDMetadata**](DefaultApi.md#getOSMNSDMetadata) | **GET** /repo/manoprovider/{mpid}/nsds | 
[**getOSMNSDMetadataByKOSMMANOID**](DefaultApi.md#getOSMNSDMetadataByKOSMMANOID) | **GET** /repo/manoprovider/{mpid}/nsds/{nsdid} | 
[**getOSMVNFMetadata**](DefaultApi.md#getOSMVNFMetadata) | **GET** /repo/manoprovider/{mpid}/vnfds | 
[**getOSMVNFMetadataByKOSMMANOID**](DefaultApi.md#getOSMVNFMetadataByKOSMMANOID) | **GET** /repo/manoprovider/{mpid}/vnfds/{vxfid} | 
[**getProperties**](DefaultApi.md#getProperties) | **GET** /repo/admin/properties | 
[**getPropertyById**](DefaultApi.md#getPropertyById) | **GET** /repo/admin/properties/{propid} | 
[**getSubscribedResourceById**](DefaultApi.md#getSubscribedResourceById) | **GET** /repo/admin/subscribedresources/{smId} | 
[**getSubscribedResources**](DefaultApi.md#getSubscribedResources) | **GET** /repo/admin/subscribedresources | 
[**getUserById**](DefaultApi.md#getUserById) | **GET** /repo/admin/users/{userid} | 
[**getUserSessions**](DefaultApi.md#getUserSessions) | **GET** /repo/sessions | 
[**getUsers**](DefaultApi.md#getUsers) | **GET** /repo/admin/users | 
[**getVxFMetadataByID**](DefaultApi.md#getVxFMetadataByID) | **GET** /repo/vxfs/{vxfid} | 
[**getVxFMetadataByUUID**](DefaultApi.md#getVxFMetadataByUUID) | **GET** /repo/vxfs/uuid/{uuid} | 
[**getVxFOnBoardedDescriptorById**](DefaultApi.md#getVxFOnBoardedDescriptorById) | **GET** /repo/admin/vxfobds/{mpid} | 
[**getVxFOnBoardedDescriptorByIdCheckMANOProvider**](DefaultApi.md#getVxFOnBoardedDescriptorByIdCheckMANOProvider) | **GET** /repo/admin/vxfobds/{mpid}/status | 
[**getVxFOnBoardedDescriptors**](DefaultApi.md#getVxFOnBoardedDescriptors) | **GET** /repo/admin/vxfobds | 
[**getVxFofUser**](DefaultApi.md#getVxFofUser) | **GET** /repo/users/{userid}/vxfs/{vxfid} | 
[**getVxFs**](DefaultApi.md#getVxFs) | **GET** /repo/admin/vxfs | 
[**logoutUser**](DefaultApi.md#logoutUser) | **GET** /repo/sessions/logout | 
[**oauth2Sessions**](DefaultApi.md#oauth2Sessions) | **GET** /repo/oauth2 | 
[**oauth2login**](DefaultApi.md#oauth2login) | **GET** /repo/oauth2/login | 
[**offBoardDescriptor**](DefaultApi.md#offBoardDescriptor) | **PUT** /repo/admin/vxfobds/{mpid}/offboard | 
[**offBoardExperimentDescriptor**](DefaultApi.md#offBoardExperimentDescriptor) | **PUT** /repo/admin/experimentobds/{mpid}/offboard | 
[**onBoardDescriptor**](DefaultApi.md#onBoardDescriptor) | **PUT** /repo/admin/vxfobds/{mpid}/onboard | 
[**onExperimentBoardDescriptor**](DefaultApi.md#onExperimentBoardDescriptor) | **PUT** /repo/admin/experimentobds/{mpid}/onboard | 
[**updateAppMetadata**](DefaultApi.md#updateAppMetadata) | **PUT** /repo/admin/experiments/{aid} | 
[**updateCategory**](DefaultApi.md#updateCategory) | **PUT** /repo/admin/categories/{catid} | 
[**updateDeployment**](DefaultApi.md#updateDeployment) | **PUT** /repo/admin/deployments/{id} | 
[**updateExperimentOnBoardDescriptor**](DefaultApi.md#updateExperimentOnBoardDescriptor) | **PUT** /repo/admin/experimentobds/{mpid} | 
[**updateMANOplatform**](DefaultApi.md#updateMANOplatform) | **PUT** /repo/admin/manoplatforms/{mpid} | 
[**updateMANOprovider**](DefaultApi.md#updateMANOprovider) | **PUT** /repo/admin/manoproviders/{mpid} | 
[**updateProperty**](DefaultApi.md#updateProperty) | **PUT** /repo/admin/properties/{propid} | 
[**updateSubscribedResource**](DefaultApi.md#updateSubscribedResource) | **PUT** /repo/admin/subscribedresources/{smId} | 
[**updateUserInfo**](DefaultApi.md#updateUserInfo) | **PUT** /repo/admin/users/{userid} | 
[**updateVxFMetadata**](DefaultApi.md#updateVxFMetadata) | **PUT** /repo/admin/vxfs/{bid} | 
[**updateVxFOnBoardedDescriptor**](DefaultApi.md#updateVxFOnBoardedDescriptor) | **PUT** /repo/admin/vxfobds/{mpid} | 


<a name="addANewAnauthSubscribedResource"></a>
# **addANewAnauthSubscribedResource**
> addANewAnauthSubscribedResource(body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
SubscribedResource body = new SubscribedResource(); // SubscribedResource | 
try {
    apiInstance.addANewAnauthSubscribedResource(body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#addANewAnauthSubscribedResource");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**SubscribedResource**](SubscribedResource.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="addAppMetadata"></a>
# **addAppMetadata**
> addAppMetadata(body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
List<Attachment> body = Arrays.asList(new Attachment()); // List<Attachment> | 
try {
    apiInstance.addAppMetadata(body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#addAppMetadata");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**List&lt;Attachment&gt;**](Attachment.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: Not defined

<a name="addCategory"></a>
# **addCategory**
> addCategory(body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Category body = new Category(); // Category | 
try {
    apiInstance.addCategory(body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#addCategory");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**Category**](Category.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="addDeployment"></a>
# **addDeployment**
> addDeployment(body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
DeploymentDescriptor body = new DeploymentDescriptor(); // DeploymentDescriptor | 
try {
    apiInstance.addDeployment(body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#addDeployment");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**DeploymentDescriptor**](DeploymentDescriptor.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="addExperimentOnBoardDescriptor"></a>
# **addExperimentOnBoardDescriptor**
> addExperimentOnBoardDescriptor(body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
ExperimentOnBoardDescriptor body = new ExperimentOnBoardDescriptor(); // ExperimentOnBoardDescriptor | 
try {
    apiInstance.addExperimentOnBoardDescriptor(body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#addExperimentOnBoardDescriptor");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**ExperimentOnBoardDescriptor**](ExperimentOnBoardDescriptor.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="addMANOplatform"></a>
# **addMANOplatform**
> addMANOplatform(body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
MANOplatform body = new MANOplatform(); // MANOplatform | 
try {
    apiInstance.addMANOplatform(body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#addMANOplatform");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**MANOplatform**](MANOplatform.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="addMANOprovider"></a>
# **addMANOprovider**
> addMANOprovider(body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
MANOprovider body = new MANOprovider(); // MANOprovider | 
try {
    apiInstance.addMANOprovider(body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#addMANOprovider");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**MANOprovider**](MANOprovider.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="addNewRegisterUser"></a>
# **addNewRegisterUser**
> addNewRegisterUser(body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
List<Attachment> body = Arrays.asList(new Attachment()); // List<Attachment> | 
try {
    apiInstance.addNewRegisterUser(body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#addNewRegisterUser");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**List&lt;Attachment&gt;**](Attachment.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

<a name="addSubscribedResource"></a>
# **addSubscribedResource**
> addSubscribedResource(body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
SubscribedResource body = new SubscribedResource(); // SubscribedResource | 
try {
    apiInstance.addSubscribedResource(body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#addSubscribedResource");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**SubscribedResource**](SubscribedResource.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="addUser"></a>
# **addUser**
> addUser(body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
PortalUser body = new PortalUser(); // PortalUser | 
try {
    apiInstance.addUser(body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#addUser");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**PortalUser**](PortalUser.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="addUserSession"></a>
# **addUserSession**
> addUserSession(body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
UserSession body = new UserSession(); // UserSession | 
try {
    apiInstance.addUserSession(body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#addUserSession");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**UserSession**](UserSession.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="addVxFMetadata"></a>
# **addVxFMetadata**
> addVxFMetadata(body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
List<Attachment> body = Arrays.asList(new Attachment()); // List<Attachment> | 
try {
    apiInstance.addVxFMetadata(body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#addVxFMetadata");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**List&lt;Attachment&gt;**](Attachment.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: Not defined

<a name="addVxFOnBoardedDescriptor"></a>
# **addVxFOnBoardedDescriptor**
> addVxFOnBoardedDescriptor(body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
VxFOnBoardedDescriptor body = new VxFOnBoardedDescriptor(); // VxFOnBoardedDescriptor | 
try {
    apiInstance.addVxFOnBoardedDescriptor(body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#addVxFOnBoardedDescriptor");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**VxFOnBoardedDescriptor**](VxFOnBoardedDescriptor.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="deleteApp"></a>
# **deleteApp**
> deleteApp(appid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer appid = 56; // Integer | 
try {
    apiInstance.deleteApp(appid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#deleteApp");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **appid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

<a name="deleteCategory"></a>
# **deleteCategory**
> deleteCategory(catid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer catid = 56; // Integer | 
try {
    apiInstance.deleteCategory(catid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#deleteCategory");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **catid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

<a name="deleteDeployment"></a>
# **deleteDeployment**
> deleteDeployment(id)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer id = 56; // Integer | 
try {
    apiInstance.deleteDeployment(id);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#deleteDeployment");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="deleteExperimentOnBoardDescriptor"></a>
# **deleteExperimentOnBoardDescriptor**
> deleteExperimentOnBoardDescriptor(mpid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
try {
    apiInstance.deleteExperimentOnBoardDescriptor(mpid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#deleteExperimentOnBoardDescriptor");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

<a name="deleteMANOplatform"></a>
# **deleteMANOplatform**
> deleteMANOplatform(mpid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
try {
    apiInstance.deleteMANOplatform(mpid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#deleteMANOplatform");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

<a name="deleteMANOprovider"></a>
# **deleteMANOprovider**
> deleteMANOprovider(mpid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
try {
    apiInstance.deleteMANOprovider(mpid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#deleteMANOprovider");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

<a name="deleteSubscribedResource"></a>
# **deleteSubscribedResource**
> deleteSubscribedResource(smId)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer smId = 56; // Integer | 
try {
    apiInstance.deleteSubscribedResource(smId);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#deleteSubscribedResource");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **smId** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteUser"></a>
# **deleteUser**
> deleteUser(userid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer userid = 56; // Integer | 
try {
    apiInstance.deleteUser(userid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#deleteUser");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="deleteVxF"></a>
# **deleteVxF**
> deleteVxF(vxfid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer vxfid = 56; // Integer | 
try {
    apiInstance.deleteVxF(vxfid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#deleteVxF");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **vxfid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

<a name="deleteVxFOnBoardedDescriptor"></a>
# **deleteVxFOnBoardedDescriptor**
> deleteVxFOnBoardedDescriptor(mpid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
try {
    apiInstance.deleteVxFOnBoardedDescriptor(mpid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#deleteVxFOnBoardedDescriptor");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

<a name="downloadVxFPackage"></a>
# **downloadVxFPackage**
> downloadVxFPackage(uuid, vxffile)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
String uuid = "uuid_example"; // String | 
String vxffile = "vxffile_example"; // String | 
try {
    apiInstance.downloadVxFPackage(uuid, vxffile);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#downloadVxFPackage");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **String**|  |
 **vxffile** | **String**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/gzip

<a name="getAdminAppMetadataByID"></a>
# **getAdminAppMetadataByID**
> getAdminAppMetadataByID(appid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer appid = 56; // Integer | 
try {
    apiInstance.getAdminAppMetadataByID(appid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getAdminAppMetadataByID");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **appid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAdminCategories"></a>
# **getAdminCategories**
> getAdminCategories()



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
try {
    apiInstance.getAdminCategories();
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getAdminCategories");
    e.printStackTrace();
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAdminCategoryById"></a>
# **getAdminCategoryById**
> getAdminCategoryById(catid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer catid = 56; // Integer | 
try {
    apiInstance.getAdminCategoryById(catid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getAdminCategoryById");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **catid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAdminMANOplatformById"></a>
# **getAdminMANOplatformById**
> getAdminMANOplatformById(mpid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
try {
    apiInstance.getAdminMANOplatformById(mpid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getAdminMANOplatformById");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAdminMANOplatforms"></a>
# **getAdminMANOplatforms**
> getAdminMANOplatforms()



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
try {
    apiInstance.getAdminMANOplatforms();
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getAdminMANOplatforms");
    e.printStackTrace();
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAdminMANOproviderById"></a>
# **getAdminMANOproviderById**
> getAdminMANOproviderById(mpid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
try {
    apiInstance.getAdminMANOproviderById(mpid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getAdminMANOproviderById");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAdminMANOproviders"></a>
# **getAdminMANOproviders**
> getAdminMANOproviders()



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
try {
    apiInstance.getAdminMANOproviders();
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getAdminMANOproviders");
    e.printStackTrace();
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAdminVxFMetadataByID"></a>
# **getAdminVxFMetadataByID**
> getAdminVxFMetadataByID(vxfid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer vxfid = 56; // Integer | 
try {
    apiInstance.getAdminVxFMetadataByID(vxfid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getAdminVxFMetadataByID");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **vxfid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAllApps"></a>
# **getAllApps**
> getAllApps(categoryid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Long categoryid = 789L; // Long | 
try {
    apiInstance.getAllApps(categoryid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getAllApps");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **categoryid** | **Long**|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAllAppsofUser"></a>
# **getAllAppsofUser**
> getAllAppsofUser(userid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer userid = 56; // Integer | 
try {
    apiInstance.getAllAppsofUser(userid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getAllAppsofUser");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAllDeploymentsofUser"></a>
# **getAllDeploymentsofUser**
> getAllDeploymentsofUser()



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
try {
    apiInstance.getAllDeploymentsofUser();
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getAllDeploymentsofUser");
    e.printStackTrace();
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAllVxFs"></a>
# **getAllVxFs**
> getAllVxFs(categoryid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Long categoryid = 789L; // Long | 
try {
    apiInstance.getAllVxFs(categoryid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getAllVxFs");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **categoryid** | **Long**|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAllVxFsofUser"></a>
# **getAllVxFsofUser**
> getAllVxFsofUser(userid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer userid = 56; // Integer | 
try {
    apiInstance.getAllVxFsofUser(userid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getAllVxFsofUser");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAppMetadataByID"></a>
# **getAppMetadataByID**
> getAppMetadataByID(appid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer appid = 56; // Integer | 
try {
    apiInstance.getAppMetadataByID(appid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getAppMetadataByID");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **appid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAppMetadataByUUID"></a>
# **getAppMetadataByUUID**
> getAppMetadataByUUID(uuid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
String uuid = "uuid_example"; // String | 
try {
    apiInstance.getAppMetadataByUUID(uuid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getAppMetadataByUUID");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **String**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getAppofUser"></a>
# **getAppofUser**
> getAppofUser(userid, appid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer userid = 56; // Integer | 
Integer appid = 56; // Integer | 
try {
    apiInstance.getAppofUser(userid, appid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getAppofUser");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userid** | **Integer**|  |
 **appid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getApps"></a>
# **getApps**
> getApps(categoryid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Long categoryid = 789L; // Long | 
try {
    apiInstance.getApps(categoryid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getApps");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **categoryid** | **Long**|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getCLOUDServiceCatalogComputeEndpoints"></a>
# **getCLOUDServiceCatalogComputeEndpoints**
> getCLOUDServiceCatalogComputeEndpoints(xauthtoken)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
String xauthtoken = "xauthtoken_example"; // String | 
try {
    apiInstance.getCLOUDServiceCatalogComputeEndpoints(xauthtoken);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getCLOUDServiceCatalogComputeEndpoints");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xauthtoken** | **String**|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getCLOUDServiceComputeServers"></a>
# **getCLOUDServiceComputeServers**
> getCLOUDServiceComputeServers(endPointPublicURL, cloudAccessToken)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
String endPointPublicURL = "endPointPublicURL_example"; // String | 
String cloudAccessToken = "cloudAccessToken_example"; // String | 
try {
    apiInstance.getCLOUDServiceComputeServers(endPointPublicURL, cloudAccessToken);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getCLOUDServiceComputeServers");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **endPointPublicURL** | **String**|  | [optional]
 **cloudAccessToken** | **String**|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getCategories"></a>
# **getCategories**
> getCategories()



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
try {
    apiInstance.getCategories();
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getCategories");
    e.printStackTrace();
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getCategoryById"></a>
# **getCategoryById**
> getCategoryById(catid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer catid = 56; // Integer | 
try {
    apiInstance.getCategoryById(catid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getCategoryById");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **catid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getDeploymentById"></a>
# **getDeploymentById**
> getDeploymentById(id)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer id = 56; // Integer | 
try {
    apiInstance.getDeploymentById(id);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getDeploymentById");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getEntityImage"></a>
# **getEntityImage**
> getEntityImage(uuid, imgfile)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
String uuid = "uuid_example"; // String | 
String imgfile = "imgfile_example"; // String | 
try {
    apiInstance.getEntityImage(uuid, imgfile);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getEntityImage");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **String**|  |
 **imgfile** | **String**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: image/jpeg, image/png

<a name="getExperimentOnBoardDescriptorById"></a>
# **getExperimentOnBoardDescriptorById**
> getExperimentOnBoardDescriptorById(mpid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
try {
    apiInstance.getExperimentOnBoardDescriptorById(mpid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getExperimentOnBoardDescriptorById");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getExperimentOnBoardDescriptorByIdCheckMANOProvider"></a>
# **getExperimentOnBoardDescriptorByIdCheckMANOProvider**
> getExperimentOnBoardDescriptorByIdCheckMANOProvider(mpid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
try {
    apiInstance.getExperimentOnBoardDescriptorByIdCheckMANOProvider(mpid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getExperimentOnBoardDescriptorByIdCheckMANOProvider");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getExperimentOnBoardDescriptors"></a>
# **getExperimentOnBoardDescriptors**
> getExperimentOnBoardDescriptors()



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
try {
    apiInstance.getExperimentOnBoardDescriptors();
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getExperimentOnBoardDescriptors");
    e.printStackTrace();
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getMANOplatformById"></a>
# **getMANOplatformById**
> getMANOplatformById(mpid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
try {
    apiInstance.getMANOplatformById(mpid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getMANOplatformById");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getMANOplatforms"></a>
# **getMANOplatforms**
> getMANOplatforms()



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
try {
    apiInstance.getMANOplatforms();
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getMANOplatforms");
    e.printStackTrace();
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOSMNSDMetadata"></a>
# **getOSMNSDMetadata**
> getOSMNSDMetadata(mpid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
try {
    apiInstance.getOSMNSDMetadata(mpid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getOSMNSDMetadata");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOSMNSDMetadataByKOSMMANOID"></a>
# **getOSMNSDMetadataByKOSMMANOID**
> getOSMNSDMetadataByKOSMMANOID(mpid, vxfid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
String vxfid = "vxfid_example"; // String | 
try {
    apiInstance.getOSMNSDMetadataByKOSMMANOID(mpid, vxfid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getOSMNSDMetadataByKOSMMANOID");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |
 **vxfid** | **String**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOSMVNFMetadata"></a>
# **getOSMVNFMetadata**
> getOSMVNFMetadata(mpid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
try {
    apiInstance.getOSMVNFMetadata(mpid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getOSMVNFMetadata");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getOSMVNFMetadataByKOSMMANOID"></a>
# **getOSMVNFMetadataByKOSMMANOID**
> getOSMVNFMetadataByKOSMMANOID(mpid, vxfid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
String vxfid = "vxfid_example"; // String | 
try {
    apiInstance.getOSMVNFMetadataByKOSMMANOID(mpid, vxfid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getOSMVNFMetadataByKOSMMANOID");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |
 **vxfid** | **String**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getProperties"></a>
# **getProperties**
> getProperties()



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
try {
    apiInstance.getProperties();
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getProperties");
    e.printStackTrace();
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getPropertyById"></a>
# **getPropertyById**
> getPropertyById(propid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer propid = 56; // Integer | 
try {
    apiInstance.getPropertyById(propid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getPropertyById");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **propid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getSubscribedResourceById"></a>
# **getSubscribedResourceById**
> getSubscribedResourceById(smId)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer smId = 56; // Integer | 
try {
    apiInstance.getSubscribedResourceById(smId);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getSubscribedResourceById");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **smId** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getSubscribedResources"></a>
# **getSubscribedResources**
> getSubscribedResources()



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
try {
    apiInstance.getSubscribedResources();
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getSubscribedResources");
    e.printStackTrace();
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getUserById"></a>
# **getUserById**
> getUserById(userid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer userid = 56; // Integer | 
try {
    apiInstance.getUserById(userid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getUserById");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getUserSessions"></a>
# **getUserSessions**
> getUserSessions()



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
try {
    apiInstance.getUserSessions();
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getUserSessions");
    e.printStackTrace();
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getUsers"></a>
# **getUsers**
> getUsers()



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
try {
    apiInstance.getUsers();
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getUsers");
    e.printStackTrace();
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getVxFMetadataByID"></a>
# **getVxFMetadataByID**
> getVxFMetadataByID(vxfid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer vxfid = 56; // Integer | 
try {
    apiInstance.getVxFMetadataByID(vxfid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getVxFMetadataByID");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **vxfid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getVxFMetadataByUUID"></a>
# **getVxFMetadataByUUID**
> getVxFMetadataByUUID(uuid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
String uuid = "uuid_example"; // String | 
try {
    apiInstance.getVxFMetadataByUUID(uuid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getVxFMetadataByUUID");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **String**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getVxFOnBoardedDescriptorById"></a>
# **getVxFOnBoardedDescriptorById**
> getVxFOnBoardedDescriptorById(mpid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
try {
    apiInstance.getVxFOnBoardedDescriptorById(mpid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getVxFOnBoardedDescriptorById");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getVxFOnBoardedDescriptorByIdCheckMANOProvider"></a>
# **getVxFOnBoardedDescriptorByIdCheckMANOProvider**
> getVxFOnBoardedDescriptorByIdCheckMANOProvider(mpid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
try {
    apiInstance.getVxFOnBoardedDescriptorByIdCheckMANOProvider(mpid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getVxFOnBoardedDescriptorByIdCheckMANOProvider");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getVxFOnBoardedDescriptors"></a>
# **getVxFOnBoardedDescriptors**
> getVxFOnBoardedDescriptors()



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
try {
    apiInstance.getVxFOnBoardedDescriptors();
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getVxFOnBoardedDescriptors");
    e.printStackTrace();
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getVxFofUser"></a>
# **getVxFofUser**
> getVxFofUser(userid, vxfid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer userid = 56; // Integer | 
Integer vxfid = 56; // Integer | 
try {
    apiInstance.getVxFofUser(userid, vxfid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getVxFofUser");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userid** | **Integer**|  |
 **vxfid** | **Integer**|  |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="getVxFs"></a>
# **getVxFs**
> getVxFs(categoryid)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Long categoryid = 789L; // Long | 
try {
    apiInstance.getVxFs(categoryid);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#getVxFs");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **categoryid** | **Long**|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="logoutUser"></a>
# **logoutUser**
> logoutUser()



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
try {
    apiInstance.logoutUser();
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#logoutUser");
    e.printStackTrace();
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="oauth2Sessions"></a>
# **oauth2Sessions**
> oauth2Sessions(oath2serverurl, oath2requestkey)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
String oath2serverurl = "oath2serverurl_example"; // String | 
String oath2requestkey = "oath2requestkey_example"; // String | 
try {
    apiInstance.oauth2Sessions(oath2serverurl, oath2requestkey);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#oauth2Sessions");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **oath2serverurl** | **String**|  | [optional]
 **oath2requestkey** | **String**|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a name="oauth2login"></a>
# **oauth2login**
> oauth2login(code)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
String code = "code_example"; // String | 
try {
    apiInstance.oauth2login(code);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#oauth2login");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **code** | **String**|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/html

<a name="offBoardDescriptor"></a>
# **offBoardDescriptor**
> offBoardDescriptor(mpid, body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
VxFOnBoardedDescriptor body = new VxFOnBoardedDescriptor(); // VxFOnBoardedDescriptor | 
try {
    apiInstance.offBoardDescriptor(mpid, body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#offBoardDescriptor");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |
 **body** | [**VxFOnBoardedDescriptor**](VxFOnBoardedDescriptor.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="offBoardExperimentDescriptor"></a>
# **offBoardExperimentDescriptor**
> offBoardExperimentDescriptor(mpid, body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
ExperimentOnBoardDescriptor body = new ExperimentOnBoardDescriptor(); // ExperimentOnBoardDescriptor | 
try {
    apiInstance.offBoardExperimentDescriptor(mpid, body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#offBoardExperimentDescriptor");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |
 **body** | [**ExperimentOnBoardDescriptor**](ExperimentOnBoardDescriptor.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="onBoardDescriptor"></a>
# **onBoardDescriptor**
> onBoardDescriptor(mpid, body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
VxFOnBoardedDescriptor body = new VxFOnBoardedDescriptor(); // VxFOnBoardedDescriptor | 
try {
    apiInstance.onBoardDescriptor(mpid, body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#onBoardDescriptor");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |
 **body** | [**VxFOnBoardedDescriptor**](VxFOnBoardedDescriptor.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="onExperimentBoardDescriptor"></a>
# **onExperimentBoardDescriptor**
> onExperimentBoardDescriptor(mpid, body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
ExperimentOnBoardDescriptor body = new ExperimentOnBoardDescriptor(); // ExperimentOnBoardDescriptor | 
try {
    apiInstance.onExperimentBoardDescriptor(mpid, body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#onExperimentBoardDescriptor");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |
 **body** | [**ExperimentOnBoardDescriptor**](ExperimentOnBoardDescriptor.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateAppMetadata"></a>
# **updateAppMetadata**
> updateAppMetadata(aid, body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer aid = 56; // Integer | 
List<Attachment> body = Arrays.asList(new Attachment()); // List<Attachment> | 
try {
    apiInstance.updateAppMetadata(aid, body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#updateAppMetadata");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **aid** | **Integer**|  |
 **body** | [**List&lt;Attachment&gt;**](Attachment.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: Not defined

<a name="updateCategory"></a>
# **updateCategory**
> updateCategory(catid, body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer catid = 56; // Integer | 
Category body = new Category(); // Category | 
try {
    apiInstance.updateCategory(catid, body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#updateCategory");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **catid** | **Integer**|  |
 **body** | [**Category**](Category.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateDeployment"></a>
# **updateDeployment**
> updateDeployment(id, body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer id = 56; // Integer | 
DeploymentDescriptor body = new DeploymentDescriptor(); // DeploymentDescriptor | 
try {
    apiInstance.updateDeployment(id, body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#updateDeployment");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  |
 **body** | [**DeploymentDescriptor**](DeploymentDescriptor.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateExperimentOnBoardDescriptor"></a>
# **updateExperimentOnBoardDescriptor**
> updateExperimentOnBoardDescriptor(mpid, body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
ExperimentOnBoardDescriptor body = new ExperimentOnBoardDescriptor(); // ExperimentOnBoardDescriptor | 
try {
    apiInstance.updateExperimentOnBoardDescriptor(mpid, body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#updateExperimentOnBoardDescriptor");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |
 **body** | [**ExperimentOnBoardDescriptor**](ExperimentOnBoardDescriptor.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateMANOplatform"></a>
# **updateMANOplatform**
> updateMANOplatform(mpid, body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
MANOplatform body = new MANOplatform(); // MANOplatform | 
try {
    apiInstance.updateMANOplatform(mpid, body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#updateMANOplatform");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |
 **body** | [**MANOplatform**](MANOplatform.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateMANOprovider"></a>
# **updateMANOprovider**
> updateMANOprovider(mpid, body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
MANOprovider body = new MANOprovider(); // MANOprovider | 
try {
    apiInstance.updateMANOprovider(mpid, body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#updateMANOprovider");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |
 **body** | [**MANOprovider**](MANOprovider.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateProperty"></a>
# **updateProperty**
> updateProperty(catid, body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer catid = 56; // Integer | 
PortalProperty body = new PortalProperty(); // PortalProperty | 
try {
    apiInstance.updateProperty(catid, body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#updateProperty");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **catid** | **Integer**|  |
 **body** | [**PortalProperty**](PortalProperty.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateSubscribedResource"></a>
# **updateSubscribedResource**
> updateSubscribedResource(smId, body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer smId = 56; // Integer | 
SubscribedResource body = new SubscribedResource(); // SubscribedResource | 
try {
    apiInstance.updateSubscribedResource(smId, body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#updateSubscribedResource");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **smId** | **Integer**|  |
 **body** | [**SubscribedResource**](SubscribedResource.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateUserInfo"></a>
# **updateUserInfo**
> updateUserInfo(userid, body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer userid = 56; // Integer | 
PortalUser body = new PortalUser(); // PortalUser | 
try {
    apiInstance.updateUserInfo(userid, body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#updateUserInfo");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userid** | **Integer**|  |
 **body** | [**PortalUser**](PortalUser.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a name="updateVxFMetadata"></a>
# **updateVxFMetadata**
> updateVxFMetadata(bid, body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer bid = 56; // Integer | 
List<Attachment> body = Arrays.asList(new Attachment()); // List<Attachment> | 
try {
    apiInstance.updateVxFMetadata(bid, body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#updateVxFMetadata");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bid** | **Integer**|  |
 **body** | [**List&lt;Attachment&gt;**](Attachment.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: Not defined

<a name="updateVxFOnBoardedDescriptor"></a>
# **updateVxFOnBoardedDescriptor**
> updateVxFOnBoardedDescriptor(mpid, body)



### Example
```java
// Import classes:
//import io.swagger.client.ApiException;
//import io.swagger.client.api.DefaultApi;


DefaultApi apiInstance = new DefaultApi();
Integer mpid = 56; // Integer | 
VxFOnBoardedDescriptor body = new VxFOnBoardedDescriptor(); // VxFOnBoardedDescriptor | 
try {
    apiInstance.updateVxFOnBoardedDescriptor(mpid, body);
} catch (ApiException e) {
    System.err.println("Exception when calling DefaultApi#updateVxFOnBoardedDescriptor");
    e.printStackTrace();
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mpid** | **Integer**|  |
 **body** | [**VxFOnBoardedDescriptor**](VxFOnBoardedDescriptor.md)|  | [optional]

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

