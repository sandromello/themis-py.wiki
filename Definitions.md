**TODO: In development**

### Policies and Pools

A policy is a set of rules that strictly control the behavior of messages sent and received, the configuration is very flexible, so every policy will compare the objects of a particular connection and tries to match with Source and Destination rules in policies, for each one you can specify a group to match different conditions of a particular connection.

A connection to milter will loop for all the policies configured on the system, to save resources you could use pools of policies
A pool is a set of server names for running isolated policies, each pool could have multiple policies. How does it work?

##### For every new connection

- The milter get the hostname of the MTA that is establishing the connection;
- Certifies that the the server belongs to a pool;
- Execute every policy on that corresponding pool ONLY.

##### What are the benefits of using pools?

- Saving resources: preveting the execution of policies that does not belong to a particular connection;
- Segment the logic of MTA's: this way it's possible to have groups of policies: outbound, inbound, dedicated_servers, etc;
- No need for creating new policy servers to coverage all your MTA logic business;
- Connections that don't belong to a particular policy should not be executed and scramble the data.

#### Policies - attributes

As stated before, the policies strictly control the behavior of messages, that control comes over the attributes, each attribute control a specific behavior of a particular connection, the list bellow has the description of each attribute:

- **Source** - Match the FROM of a connection
- **Destination** - Match the TO of a connection
- **Enable** - Enable or disable the policy
- **Type** - If it's a regular policy, or should bypass the connection
- **Priority** - The priority of the policy
- **JailBy** - By which criteria the object is going to be rate limited and stored
- **JailSpec** - The specification of how many messages the object could process
- **JailAction** - The behavior in case of reaching the condition of JailSpec
- **ReplyData** - The message to be sent when rejecting the connection
- **OnlyHeaders** - This policy should only process the ActionHeaders behavior
- **CountRCPT** - In case of multiple recipients will count each of then as the total of requests
- **StopHere** - Stop processing additional policies
- **RequestsMon** - Monitor the requests of this policy
- **SubjectProbation** - Time (hours) in which the data stored for the feature subjectReputationFeature should be maintained 
- **CountSentProbation** - Time (hours) in which the data stored for the feature countSentMessagesFeature should be maintained 
- **IpProbation** - Time (hours) in which the data stored for the feature ipReputationFeature should be maintained 
- **BlockProbation** - Time (hours) in which the data stored for the feature rateReputationFeature should be maintained
- **ActionHeaders** - Tries to match a header in a message and then add a new header to the current message
- **SPF** - Activate SPF validation

#### Policies - attribute values

It's not necessary to set all the attributes above, there only two attributes required: Source and Destination, after the creation it's possible to see the default values of all attributes, check the [command line reference guide](https://github.com/sandromello/themis-py/wiki/Command-Line-Tool) for examples.

##### Type attribute

- **bypass:** It will bypass the connection only if the Source has match
- **bypass+:** It will bypass the connection if the Source and Destination match
- **regular:** A regular policy

##### Priority attribute
Int type defining the priority of the policy

##### JailBy attribute

- **SenderIP:** Use the sender ip address connection as object
- **Sender:** Use the MAILFROM as object
- **Sender+:** Use SASLUsername if it's present, otherwise use the MAILFROM as object
- **SenderDomain:** Use the domain on MAILFROM as object
- **SenderDomain+:** Use the domain on SASLUsername if it's present, otherwise use the domain of the MAILFROM as object
- **SASLUsername:** Use the name of the user authenticated by SMTP instead of MAILFROM

**Note:** Sender+ always match something, SASLUsername only match authenticated users

##### JailAction attribute

- **block** - Block the connection, the user will receive an error sending the e-mail
- **hold** - Hold the message in postfix hold queue
- **monitor** - Accept the connection and don't do nothing

##### ReplyData attribute
The message to sent when the client is blocked, must include the placeholder "%s"

##### Probation attributes
Float type defining the time of probation in hours

##### Source/Destination
It's possible to specify a keyword "any" that reference to any kind of object or add a group name, this group should be created first

##### Enable/OnlyHeaders/CountRCPT/RequestsMon/SPF
Boolean value, accept TRUE or FALSE in upper case

### Group

- Explain what kind of objects could created on groups
- Reserved words
- How groups works, loop, etc

### Metadata

- Explain why they useful
- List and explain every attribute 

### Features

- List and explain every feature