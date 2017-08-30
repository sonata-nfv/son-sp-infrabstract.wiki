The WIM adaptor is required to support multiple technologies usually providing different levels of abstraction and a variety of supported features. Under all those circumstances the WIM should be able to adapt the NFVO request to the closed possible mapping for each technology. This section provides an overlook on the possible cases and attempes a priliminary specification of the component internal architecture. Currently there are two main deployment cases for the WIM Adaptor, subject of the actual WAN technology and management: 

**Case 1: Programmatic Network Control (i.e. SDN based)**
This case is considered as the primary target for the WIM adaptor, aligned with the view of ETSI NFV presented in the NFV-MAN document [[WikiBibliography#ETSI_NFV_MAN]]. The substrate networking infrastructure is controlled by Network Controllers that support open and programmatic interfaces (i.e. SDN), thus the WIM interfaces with those Network Controllers in order to provide multi-tenancy, programmability and isolation summarised as Network-as-a-Service (NaaS). 

**Case 2: Non-programmatic Network Control (legacy Network Management)**
This case is considered where actual programmatic interfaces are not available and where casual Network Management Systems are used for the resource management and operation of the WAN infrastructures. In this case it is expected that the service requests will be signalled through the OSS/BSS system and not directly through the WIM. This case is therefore considered out of scope for the SONATA's WIM adaptor component. 

There can be seen two distinct cases: 

**VNFs accross multiple NFVI-PoP locations with pre-provisioned end-to-end links.** 
This is the case virtualisation is supported via network overlays. End-to-end connectivity chain is crossing transparently one or more network domains and trust/organizational boundaries, built upon a pre-allocated static WAN connectivity service (e.g. E-Line, E-LAN, IP/MPLS VPN). This scenario is the most simple, hence less dynamic. Even if the WAN overlay network is not pre-provisioned, assuming the existence of a dynamic __Network-as-a-Service__ (NaaS) oriented NMS, the actions to be taken will be the provision of the trunk between the PoPs.

**VNFs accross multiple NFVI-PoP locations with an SDN based NaaS capable WIM.**
In this  case the SDN-based control in the WAN is leveraged in order to build a richer (in features) and more dynamic network environment that can support the NaaS model and provision WAN connectivity on demand. The scenario implementation is more complex and requires coordinated control of NFVI and WAN resources. This case is the one that will be supported and implemented by SONATA MANO framework. 
According to ETSI standard this last case can also be divided into three more scenarios. As the discussion of these scenarios is outside the scope of this document, we summarise them below and we forward the reader to ETSI standard for details. In summary, three relevant scenarios can be seen: 

* **NFVI-PoP and WAN in a common trust domain**: in this scenario WIM implements the application-control interface and uses directly the services exposed by the northbound interface of the WAN SDN controller. The WAN SDN controller, administered by the WAN operator, is in charge of managing the underlying physical resources. 
* **NFVI-PoP and WAN in different trust domains - client access to virtual WAN resources**: this scenario extends the previous by defining a 2-level hierarchy of SDN controllers - C (Client, administratively part of the endpoints' NFVI-PoP trust domain) and P (Provider, administratively part of the WAN).  To support multiple client networks, the WAN P controller provides a unique set of abstracted resources to each client
* **NFVI-PoP and WAN in different trust domains - client access to physical host resources**: in this scenario the WIM requests network resources through an SDN controller, which interacts directly with the network nodes. This means that the client SDN controller is being provided direct access to control a subset of the WAN network resources.

Other more complex scenarios with different levels of SDN hierarchies and support for recursiveness in the SDN architecture are considered out of SONATA scope. In this view, the WIM Infrastructure Adaptor needs to identify the type of WIM and the level of abstraction in order to efficiently support and map service requests with the appropriate wrapper. For example the ability of a WIM to interact directly with the network elements might provide more refined control on the provisioning and management of the requested network resources. The identification and classification of WIM capabilities is signaled/configured during the registration process. 

The figure below presents a preliminary architecture of the internal components of the WIM adaptor. 

![Software Architecture of the upper part of the WIM Infrastructure Adaptor.](http://wiki.sonata-nfv.eu/images/2/2f/Wimadaptor.png)

Northbound-wise, the WIM adaptor interfaces with the RabbitMQ Message Bus. Southbound-wise, the WIM adaptor interfaces with the WIM(s). A specific wrapper is used depending WIM implementation and supported interfaces. Assuming SDN-based WAN, possible candidates for WIM may be ONOS, OpenContrail or OpenDayLight (ODL) using Virtual Tenant Network (VTN) for the NaaS provision. 

## Data Model

The data model used to represent WIM was defined to include multiple NFVI-PoP and multiple WAN area (i.e. multiple WIMs). The following image shows an abstract view of the overall NFVI model.

![An abstract view of the overall NFVI model used by the Infrastructure Abstraction, including the multi-WIM/multi-VIM abstraction](http://wiki.sonata-nfv.eu/images/b/b5/NFVIModel.png)

More information on the WIM-Specific data model are available in the VNT WIM wrapper section

## VTN WIM Wrapper
OpenDaylight is an open source SDN Platform that delivers inter-operable, programmable networks. One of it's components is VTN Manager, that manages the virtual network at VTN (Virtual Tenant Network) level. VTN is able to set traffic flow rules, that allow or prohibit communication, as well as redirect packets that meet a particular condition. It exposes its functionality through a northbound interface, implemented through a REST API, that allows controlling rules table and managing virtual network resources. In the scope of SONATA, we implemented a prototype of a WIM, used for managing the WAN between NFVI-PoPs, which is based on OpenDaylight VTN manager. Through VTN in fact, virtual bridges can be created upon physical SDN switches, allowing the forwarding scheme of each flow to be defined programmatically. By this means, the IA can control and configure the WAN to redirect traffic belonging to specific service instance through the needed NFVI-PoP, using the relevant WIM wrapper. The wrapper communicates with the VTN WIM via REST API. The routing complexity is delegated by the IA to the WIM itself since all the WAN topology and routing information are outside the IA scope. Therefore, the VTN WIM wrapper must only forge a request for the VTN WIM containing the details of the traffic flow to be diverted, and the ordered list of the NFVI-PoP to be traversed. Anyway, managing complex topology in such an abstract way brings interesting challenges. For example, one must provide an identifier for each PoP which is both part of the IA data model (i.e. IA generated UUID) and understandable by the WIM, which could be managed by a third actor with respect to the SONATA SP operator. Moreover, optimising routing on complex topology in a dynamic and programmatic way is a well-known theoretical problem. 

