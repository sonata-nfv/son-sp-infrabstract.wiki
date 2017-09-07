WAN Infrastracture Manager (WIM) provides connectivity services between the NFVI-POPs and connectivity to Physical Network Functions. This functional block may be **added as a specialized VIM**, in particular for new greenfield virtualised deployments. Alternatively, a WIM can also be an existing component of the ***OSS/BSS functional block***. 

The main functionalities offered by WIM are: 

* Compute a path based on quality assurance factors such as jitter, RTT, delay and bandwidth calendaring.
* Establish connectivity over the physical network (e.g. set of MPLS tunnels).
* Provide a northbound interface to the higher layers, e.g. NFVO, to provide connectivity services between NFVI-PoPs or to physical network functions.
* Invoke the underlying NFVI network southbound interfaces, whether they are Network Controllers or Network Functions, to construct the service within the domain.

The role of WIM is important both in the multi-PoP scenarios, i.e multiple NFVI-PoPs interconnected via WAN links (can be over multiple WANs), and in single NFVI-PoP environments (central data-center for NFV based services), i.e. traffic management from the edge towards the NFVI-PoP. End-to-end connectivity between VMs hosted on different NFVI-PoPs requires the provision of network resources in three domains: 

* internal networks of each NFVI-PoP (enforced by the local VIM instance)
* gateway routers at the edge of each NFVI-PoP 
* WAN network between them, multiple WANs may exist. Attention needs to be drawn at the different trust or organisational boundaries that are expected to exist between the NFVI-PoP and the WAN domains and may affect the level of information disclosure for the network substrate.

An example network topology to understand the positioning of the WIM in the general view of ETSI NFV is shown in 
the following figure.

![Example network topology including the WIM](http://wiki.sonata-nfv.eu/images/c/ca/Wimcontrol.png)

For this example, multiple connectivity services are requested by the Resource Orchestration component of the NFVO:
* Virtual network between gateway in NFVI-PoP 1 and VNF1.
* Virtual network between gateway in NFVI-PoP 2 and VNF2.
* Virtual network between gateway in NFVI-PoP 1 and gateway in NFVI-PoP 2.
* Physical connectivity service between the physical Endpoint 1 and a gateway in NFVI-PoP 1.
* Physical connectivity service between the physical Endpoint 2 and a gateway in NFVI-PoP 2.

For this example, multiple connectivity services are requested by the Resource Orchestration component of the NFVO:
* Virtual network between gateway in NFVI-PoP 1 and VNF1.
* Virtual network between gateway in NFVI-PoP 2 and VNF2.
* Virtual network between gateway in NFVI-PoP 1 and gateway in NFVI-PoP 2.
* Physical connectivity service between the physical Endpoint 1 and a gateway in NFVI-PoP 1.
* Physical connectivity service between the physical Endpoint 2 and a gateway in NFVI-PoP 2.

This requires each NFVI-PoP VIM to establish a virtual network within its NFVI-PoP, the WIM to establish a virtual network between the NFVI-PoP 1 gateway and the NFVI-PoP 2 gateway, the WIM to establish connectivity between
* the PNF endpoint1 and NFVI-PoP 1 gateway, and the NFVI-PoP 2 VIM to establish connectivity between PNF
* endpoint 2 and the NFVI-PoP 2 gateway.

In the context of the above section, WIM Adaptor role in SONATA follows the functionalities offered by the VIM adaptor, solely focusing on the abstraction of the WAN towards the MANO framework.

