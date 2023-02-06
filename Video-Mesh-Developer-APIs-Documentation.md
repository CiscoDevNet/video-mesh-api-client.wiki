## Overview
Video Mesh Developer APIs are a powerful set of tools that enables you to monitor and troubleshoot your Video Mesh deployments. You can troubleshoot an issue by triggering an on-demand test from the Webex Developer Portal and debug the issue by retrieving analytics and monitoring data using the APIs. The data retrieved from the Monitoring APIs can be integrated with your custom monitoring application.\
The APIs are available at https://developer.webex.com/docs/api/v1/video-mesh. 


## Access Details
1. Login to the Developer Portal with a user account that has Org Admin privileges.\
2. You should be able to view a list of Video mesh APIs as shown below.
 
![list of Video Mesh APIs](https://github.com/CiscoDevNet/video-mesh-api-client/blob/master/docs/images/list%20of%20Video%20Mesh%20APIS.png)

## Triggering an API
Before you begin, enable **Use personal access token** in the portal for triggering the APIs.\

![enable personal access token](https://github.com/CiscoDevNet/video-mesh-api-client/blob/master/docs/images/enable%20personal%20access%20token.png)
 
I.	To trigger **“GET” APIs**, follow the steps below.\
        1. Click on the specific **“GET” API** you want to trigger.\
        2. The APIs take Organization ID / Cluster ID / Node ID as a parameter along with the time range.\

 
The main **List** APIs take Organization ID as a parameter along with the time range.\
![query parameters](https://github.com/CiscoDevNet/video-mesh-api-client/blob/master/docs/images/query%20parameters.png)
 

NOTE: You can get the Organization ID from this API: \
https://developer.webex.com/docs/api/v1/organizations \
You can get the list of IDs of all clusters and nodes of the organization using this API: \
https://developer.webex.com/docs/api/v1/video-mesh/list-cluster-details \
![organizations](https://github.com/CiscoDevNet/video-mesh-api-client/blob/master/docs/images/organizations.png)


3.	Click **Run** and copy the **id** of the desired organization from the API response.

![execute query](https://github.com/CiscoDevNet/video-mesh-api-client/blob/master/docs/images/execute%20query.png) 



![sample response](https://github.com/CiscoDevNet/video-mesh-api-client/blob/master/docs/images/sample%20response.png)

 

 

4.	The API response returned from the main **List** APIs has data containing the clusterId/nodeId which you can use in other APIs. **Input** the IDs as shown here:

![input clusterId](https://github.com/CiscoDevNet/video-mesh-api-client/blob/master/docs/images/input%20clusterId.png)



![input nodeId](https://github.com/CiscoDevNet/video-mesh-api-client/blob/master/docs/images/input%20nodeId.png)
 

 
The **Response Properties** section in the Developer Portal provides details of the data that the APIs return.

## Using Integrations for Third-party Applications
To use integrations, create one with “spark-admin:video_mesh_api_read” scope at https://developer.webex.com/my-apps/new/integration 

You can find details of creating and using integrations here: https://developer.webex.com/blog/real-world-walkthrough-of-building-an-oauth-webex-integration


## Video Mesh API Details
The following APIs are currently available: 
### 1.Cluster and Node Availability 
Returns data consisting of the timeline of availability information for clusters (Available/Partially Available/Unavailable) and nodes (Available/Unavailable). 

### 2.Media Health Monitor Tool Results
Returns the trend of results from the Media Health Monitor tool that runs on a Video Mesh node (if enabled). It helps in identifying and diagnosing SIP signaling, Media Signaling, and Media Cascade Path issues.

### 3.Overflow to Cloud
Returns the trend data for the number of call legs that overflowed to cloud clusters and the reasons for the overflows.

### 4.Cluster Call Redirects
Returns the trend data for the number of call legs that were redirected to other On-Premise clusters and the reasons for the redirects.

### 5.Reachability Test Results
Returns the trend of results of the port reachability checks run on a Video Mesh Node to Webex Cloud data centers. It helps in identifying and diagnosing issues related to port reachability.
	 
### 6. Clusters Utilization
Returns the trend data for the resource utilization metrics in the Video Mesh cluster, such as Peak and Average CPU and Maximum number of Active Call Legs.

### 7. Clusters Details
Returns the details of all clusters registered in the organization such as nodes registered, upgrade schedule, upgrade timezone etc.

\
The below APIs support only a limited time range of past 1 week for the requests:
1.	Media Health Monitor Tool Results 
2.	Reachability Test Results

Based on the time range selected, the data aggregation interval for some of the API response changes. This is indicated in the **aggregationInterval** attribute of the API response.
- <= 24 hours - The data aggregation interval is 10 mins 
- \> 24 hours AND  <=7 Days  - The data aggregation interval is 1 hour 
- \> 7 days and <= 30 Days - The data aggregation interval is 3 hours
- \> 30 days and <= 90 Days - The data aggregation interval is 8 hours

There may be a delay of up to 30 minutes for the latest aggregated data to be available in the API.

This data aggregation interval is applicable to the below APIs, and their minimum refresh time is 10 minutes.
1.	Overflow to Cloud
2.	Cluster Call Redirects
3.	Cluster Utilization

The Media Health Monitor Tests and Reachability Tests are invoked periodically on the nodes at intervals of 1 hour and 4 hours respectively.  The APIs show the data of new test runs on data of new test runs only after this period has elapsed.


## Third-party Client Application 
A sample third-party client application built using the Webex Video Mesh APIs can be referenced at https://github.com/CiscoDevNet/video-mesh-api-client
