###  WIM-VTN Wrapper  

In order to control the WAN, we are using VTN Manager, a component of OpenDaylight, that allows us to manage the network using SDN technologies. With the VTN we are able to set traffic flow rules, controlling the network traffic, allowing, prohibiting or redirecting the packets that match the conditions applied. The WIM-VTN wrapper consists of a RESTful API, as well as a SQLite DB, that need to be located both in the same host PC that OpenDaylight+VTN Manager are installed. These parts, the API and the WIM_info DB compose the new SONATA custom WIM, catered to the projects needs. The RESTful API in practice, is integrated upon the already existent VTN REST API and acts as a wrapper for the IA component, combining multiple VTN functions in a single call. The WIM_info database provides information about the hardware configuration of the infrastructure owner. The owner needs an SDN switch that he will have configured and registered to be controlled by ODL+VTN. 
![](http://wiki.sonata-nfv.eu/images/2/23/Multi_WIM.jpg)

This information can only be provided by the owner and as a result when the SONATA custom WIM is installed, the owner also has to populate the database with the required data. This data includes a particular segment of their deployment, the port id and virtual bridge name of where this segment is attached to the SDN switch, as well as an approximate physical location.


Below we list the REST API calls available and their functions: 

===== Add Service Configuration =====
Add a network traffic flow rule to our VTN-controlled WAN. The call is send along with information on the various pair-redirections we want our network traffic to have. The ingress and egress segments are defined, as well as the PoPs that we need the traffic to be redirected into. The WIM uses the database to find out to which physical ports of our SDN switch these segments and PoPs are allocated. Afterwards, the WIM sets, through the VTN, the redirection rules from the source to the PoPs and finally to the final destination. Finally the service or "flow", is saved locally.

uri: <code>5000/flowchart/</code>

data: <code>{ "instance_id": String, "in_seg": String, "out_seg": String, "ports": [ { "port": String, "order": Integer } ] }</code>, ''int_seg'', ''out_seg'', as well as the ''port'' field identifying the NFVI-PoP, must be expressed in CIDR form (e.g. xxx.yyy.zzz.hhh/pp)

return: 200

===== List Flows =====
Calls for a list of all the flows or services that have been set so far. 

uri: <code>5000/flowchart/</code>

data: <code>null</code>

return : <code>{ "flows": [] }</code>

===== List Specific Flow =====
List a specific existing flow 

uri: <code>5000/flowchart/instance_id_name</code>

data: <code>null</code>

return: <code>{"data": {"in_seg": String, "instance_id": String , "out_seg": String,</code> <code>"ports": [{"order": Integer, "port": String}]}}</code>, ''int_seg'', ''out_seg'', as well as the ''port'' field identifying the NFVI-PoP, are expressed in CIDR form (e.g. xxx.yyy.zzz.hhh/pp)

===== Delete Specific Flow =====
Delete a specific flow, if it exists

uri: <code>5000/flowchart/instance_id_name</code>

data : <code>null</code> 

return : 200

===== List Location =====
Lists the locations available in the Database 

uri: <code>5000/location/</code>

data : <code>null</code> 

return : <code>{ "locations": [] }</code>
