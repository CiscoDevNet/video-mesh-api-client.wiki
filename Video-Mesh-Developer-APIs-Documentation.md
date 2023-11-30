## Overview
Video Mesh Developer APIs are a powerful set of tools that enables you to monitor and troubleshoot your Video Mesh deployments. You can troubleshoot an issue by triggering an on-demand test from the Webex Developer Portal and debug the issue by retrieving analytics and monitoring data using the APIs. The data retrieved from the Monitoring APIs can be integrated with your custom monitoring application.\
The APIs are available at https://developer.webex.com/docs/api/v1/video-mesh. 


## Access Details
1. Login to the Developer Portal with a user account that has Org Admin privileges.
2. You should be able to view a list of Video mesh APIs as shown below.
 
<img width="255" alt="Screenshot 2023-02-06 at 10 23 18 PM" src="https://user-images.githubusercontent.com/103569144/217034089-802016dd-7dd7-460e-9290-562f73549650.png">


## Triggering an API
Before you begin, enable **"Use personal access token"** in the portal for triggering the APIs.

![enable personal access token](https://github.com/CiscoDevNet/video-mesh-api-client/blob/master/docs/images/enable%20personal%20access%20token.png)
 
I.	To trigger **“GET” APIs**, follow the steps below.
        
1.	Click on the specific **“GET” API** you want to trigger.
2.	The APIs take Organization ID / Cluster ID / Node ID as a parameter along with the time range.

![query parameters](https://github.com/CiscoDevNet/video-mesh-api-client/blob/345de8220aa2f18e9e6bb30dc337833c77f1c53a/docs/images/query%20parameters.png)

NOTE: You can get the Organization ID from this API: \
https://developer.webex.com/docs/api/v1/organizations \
You can get the list of IDs of all clusters and nodes of the organization using this API: \
https://developer.webex.com/docs/api/v1/video-mesh/list-cluster-details \
![organizations](https://github.com/CiscoDevNet/video-mesh-api-client/blob/master/docs/images/organizations.png)


3.	Click **Run** and copy the **"id"** of the desired organization from the API response.

![execute query](https://github.com/CiscoDevNet/video-mesh-api-client/blob/master/docs/images/execute%20query.png) 



![sample response](https://github.com/CiscoDevNet/video-mesh-api-client/blob/master/docs/images/sample%20response.png)

 

 

4.	Enter the IDs (node/cluster) in the fields shown below.  


![input clusterId](https://github.com/CiscoDevNet/video-mesh-api-client/blob/master/docs/images/input%20clusterId.png)



![input nodeId](https://github.com/CiscoDevNet/video-mesh-api-client/blob/master/docs/images/input%20nodeId.png)
 

 
5. The **Response Properties** section in the Developer Portal provides details of the data that the APIs return.

II. To trigger **“POST” APIs**, follow the steps below.  
1. Click on the specific **“POST” API** you want to trigger. Enter the IDs (node/cluster) in the fields shown below.

<img width="504" alt="Screenshot 2023-02-06 at 10 34 40 PM" src="https://user-images.githubusercontent.com/103569144/217036775-ccbe2dc4-59c9-4680-b227-d2d9231d67e3.png">


\
<img width="502" alt="Screenshot 2023-02-06 at 10 35 01 PM" src="https://user-images.githubusercontent.com/103569144/217036802-0eaa9573-ae26-4909-953e-d18247a821fc.png">


NOTE: While triggering a test for a cluster, you can choose to trigger the test for specific nodes of that cluster (maximum 10 for each test).
 
2. Enter the list of _nodeIds_ here:
<img width="514" alt="Screenshot 2023-02-06 at 10 41 06 PM" src="https://user-images.githubusercontent.com/103569144/217038231-db63e02d-3f5c-4310-9c8a-8c4a7197bee8.png">

3. Enter the test type here:
<img width="500" alt="Screenshot 2023-02-06 at 10 41 55 PM" src="https://user-images.githubusercontent.com/103569144/217038490-dc3eb501-337e-45c5-bff3-bb5ded024226.png">


4. The “Response” section in the Developer Portal provides details of the data returned by the APIs.
5. You will get a _“commandId”_ in the response for each test that is triggered, as shown below.
<img width="570" alt="Screenshot 2023-01-11 at 4 42 16 PM" src="https://user-images.githubusercontent.com/103569144/217039066-51b08c8c-7d0b-474f-bf54-e57d6b389a19.png">

6. This _commandId_ can be used to check the status of the triggered test as well as the result of the test once it is completed.
7. Enter the _commandId_ for **“GET”** Test status API and **“GET”** Test results API here: 
<img width="538" alt="Screenshot 2023-01-11 at 5 51 28 PM" src="https://user-images.githubusercontent.com/103569144/217039114-038352dc-6a8a-404a-add7-3e19edd9a578.png">


NOTE: Once the status of a triggered test changes to “Completed”, it will take a few minutes for the test results to be displayed.  


## Using Integrations for Third-party Applications
The Integrations listed below are supported for Video Mesh APIs. You can create new integrations at https://developer.webex.com/my-apps/new/integration 
* spark-admin:video_mesh_api_write - Used for triggering the tests on Video Mesh Clusters and Nodes. 
* spark-admin:video_mesh_api_read - Used for all other APIs to retrieve data. 

You can find details of creating and using integrations here: https://developer.webex.com/blog/real-world-walkthrough-of-building-an-oauth-webex-integration 


## Video Mesh API Details
The following APIs are currently available: 
### **1. Cluster and Node Availability**
Returns data mentioning the timeline of availability for clusters (Available/Partially Available/Unavailable) and nodes (Available/Unavailable).  

### **2. Overflow to Cloud**
Returns the data trend for the number of call legs that overflowed to cloud clusters and reasons for the overflows.

### **3. Cluster Call Redirects**
Returns the trend data for the number of call legs that were redirected to other On-Premise clusters and the reasons for the redirects.

### **4. Clusters Utilization**
Returns the data trend for the resource utilization metrics in the Video Mesh cluster, such as Peak and Average CPU, and Maximum number of Active Call Legs.

### **5. Clusters Details**
Returns the details of all clusters registered in the organization such as nodes registered, upgrade schedule, upgrade timezone etc.

### **6. Trigger Cluster and Node Troubleshooting Tests**
Triggers an On-Demand Media Health Monitor/Network/Reachability test for a cluster or node based on the input provided.  

### **7. Status of Triggered Test**
Returns the status of the test triggered using the Trigger Troubleshooting Test APIs. The test status can be “Dispatched”/”Completed”/”Errored”.

### **8. Get Test Results using Command ID**
Returns the results of the Media Health Monitor/Network/Reachability Tests triggered using Trigger Troubleshooting tests API with a Command ID.

### **9. Media Health Monitor Test Results**
Returns the results from the Media Health Monitor tool that runs on a Video Mesh Node (if enabled). It helps in identifying and diagnosing SIP Signaling, Media Signaling, and Media Cascade Path issues.

### **10. Network Test Results**
Returns the results of the following Network Tests:\
A. Bandwidth Test - Tests the bandwidth parameters of the Video Mesh Node's network by running a test from Video Mesh Node to Cloud Services.\
B. DNS Resolution Test - Tests the resolution of IP addresses related to Cloud Services, against the DNS Servers configured on the Video Mesh Node's network.\
C. HTTPS Connectivity Test - Tests whether the Video Mesh Node is able to connect to the Cloud Services via the HTTPS Protocol.\
D. WebSocket Connectivity Test - Tests whether the Video Mesh Node is able to connect to the Webex Cloud Services via WebSocket.

### **11. Reachability Test Results**
Returns the results of the port reachability checks run on a Video Mesh Node to Webex Cloud data centers. It helps in identifying and diagnosing issues related to port reachability.

### **12. Client Type Distribution Details**
Returns the distribution of various client types across Video Mesh Clusters. The supported client types are SIP Devices, Webex App VDI, Webex App Mobile, Webex App Desktop and Webex Devices. At each aggravated interval, the count represents the number of clients that joined a call during that period.

### **13. Event Threshold Configuration Details**
Returns the results for event threshold configurations using the List/Get Event Threshold Configuration APIs. It helps in showing data regarding the current thresholds being used for the generation of Video Mesh Events.

### **14. Update and Reset Event Threshold Configuration**
Updates/Resets the event threshold configuration using the Update/Reset Event Threshold Configuration APIs. It helps to change the thresholds being used for the generation of Video Mesh Events. 

\
Based on the time range selected, the data aggregation interval for some of the API response changes. This is indicated in the **aggregationInterval** attribute of the API response.
- <= 24 hours - The data aggregation interval is 10 mins 
- \> 24 hours AND  <=7 Days  - The data aggregation interval is 1 hour 
- \> 7 days and <= 30 Days - The data aggregation interval is 3 hours
- \> 30 days and <= 90 Days - The data aggregation interval is 8 hours

There may be a delay of up to 30 minutes for the latest aggregated data to be available in the API. 
The minimum time interval that can be queries is 10 mins since that is the minimum aggregation interval. 

This data aggregation interval is applicable to the APIs listed below, and their minimum refresh time is 10 minutes.
1.	Overflow to Cloud
2.	Cluster Call Redirects
3.	Cluster Utilization
4.	Client Type Distribution Details
5.	Cluster and Node Availability 

The APIs listed below support only a limited time range of the past 1 week for requests:
1.	Media Health Monitor Test Results 
2.	Reachability Test Results
3.	Network Test Results

The Media Health Monitor Tests and Reachability Tests are invoked periodically on the nodes at intervals of 6 hours, whereas the Network tests are invoked at intervals of 12 hours. The APIs show data of new test runs only after this period has elapsed.


## Video Mesh Events
The Administrators can subscribe to proactive events for Video Mesh. The supported ones are clusterCallsRedirected and orgCallsOverflowed.
The thresholds for these events can be configured using the Event Threshold Configuration APIs. 
<br/>For Detailed Documentation please check here - https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cloudCollaboration/wbxt/videomesh/cmgt_b_webex-video-mesh-deployment-guide/cmgt_b_hybrid-media-deployment-guide_chapter_0100.html#webhooks-for-video-mesh-alerts

## Rate Limiting
The APIs have Rate Limiting implemented on them at a user level. See Table below for details. 
<img width="628" alt="Screenshot 2023-02-06 at 10 11 38 PM" src="https://user-images.githubusercontent.com/103569144/217031318-f3927e39-d7bd-43d0-8eb2-04493005b527.png">


## Third-party Client Application 
A sample third-party client application built using the Webex Video Mesh APIs can be referenced at https://github.com/CiscoDevNet/video-mesh-api-client
