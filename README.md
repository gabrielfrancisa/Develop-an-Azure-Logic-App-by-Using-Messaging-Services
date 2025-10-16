# Develop-an-Azure-Logic-App-by-Using-Messaging-Services
You are an Administrator for your organization that needs to deploy Azure® Logic Apps.
In this Project, you will develop an Azure Logic App by using messaging services. 
1. First, you will deploy a Service Bus namespace to host a message queue.
2. Next, you will create a Storage account, and then you will deploy a Logic App.
3. Finally, you will send a message to trigger the Logic App.


## 1. Deploy a Service Bus namespace

Sign in to the Azure portal as Taylor-55553691@cloudslice.onmicrosoft.com

>> Create an Azure Service Bus namespace by using the values in the following table. For any property that is not specified, use the default value.

Property ------------	Value
1. Resource group	corp-datalod55553691
2. Namespace name	sb55553691
3. Location	East US
4. Pricing tier	Basic


>> Create a queue in the sb55553691 Service Bus namespace by using the values in the following table. For any property that is not specified, use the default value.

Property -----------	Value
1. Name:	messages
2. Max delivery count	20.
3. Message time to live (Days)	7
4. Enable dead lettering on message expiration	Selected
5. Enable partitioning	Selected

>> Obtain the sb55553691 Service Bus Namespace Primary Connection String, and then record it in the following Service Bus Namespace Primary Connection String text box:
Service Bus Namespace Primary Connection String


## 2. Create an Azure Storage account
>> Create a storage account by using the values in the following table. For any property that is not specified, use the default value.

Property ------------	Value
1. Resource group	corp-datalod55553691
2. Storage account name	sa55553691
3. Region	(US) East US
4. Performance	Standard
5. Redundancy	Locally-redundant storage (LRS)
6. Allow enabling anonymous access on individual containers	Selected


>> Create a container named messageoutput in the sa55553691 Storage account by using a public access level of Blob (anonymous read access for blobs only).

>> Obtain the sa55553691 key1 Storage account access key, and then enter it in the following key1 Storage Account Access Key text box:

>> key1 Storage Account Access Key


## 3. Deploy a Logic App
>> Create an Azure Logic App by using the values in the following table. For any property that is not specified, use the default value.

Property ------------	Value
1. Plan type	Consumption
2. Resource group	corp-datalod55553691
3. Logic App name	la-55553691
4. Location	East US
5. Enable log analytics	No
6. Expand this hint for guidance on creating a Logic App.

## Review the following documentation:
1. Azure Logic Apps
2. Logic App Templates
3. Open the Logic app designer.
4. To create more room for the Logic app designer, you can hide the Logic App menu.


>> Create a Service Bus trigger by using the information in the following table. For any property that is not specified, use the default value.

Property-------------	Value
1. Trigger	When a message is received in a queue (auto-complete)
2. Connection name (new)	ServiceBusConnection
3. Authentication Type	Access Key
4. Connection String	<PrimaryConnectionString>
5. Queue name	messages
6. How often do you want to check for items?	30 Second



>> Add a Create blob (V2) action by using the information in the following table. For any property that is not specified, use the default value.

Property----------------	Value
1. Action	Create blob (V2)
2. Connection name (new)	StorageConnection
3. Authentication type	Access Key
4. Azure Storage Account Name or Blob Endpoint	sa55553691
5. Azure Storage Account Access Key	<StorageAccountAccessKey>
6. Storage Account Name or Blob Endpoint	Use connection settings (sa55553691)
7. Folder path	/messageoutput
8. Blob name	Message Id
9. Blob content	@base64ToBinary(triggerBody()?['ContentData'])


## 4. Consume queue messages by Using a Logic App

1. Trigger the Logic App by sending a message that contains the content type text/plain and the content Hello World! to the messages Service Bus queue by using Service Bus Explorer.
2. Confirm that the la-55553691 Logic App was triggered by viewing the Runs history.
3. You may have to select Refresh to see the latest Logic App Runs history.The Runs history list
4. Confirm that the Logic App created a blob file in the messageoutput container, and then confirm that the file contains the content Hello World!.



## Congratulations, you have completed the Develop an Azure Logic App 
