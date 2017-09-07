The VIM Adaptor is one of the components of the Infrastructure Abstraction layer. It enables the interaction between the Service Platform components and one or more VIM. Using specific wrappers for different VIM implementations, the VIM Adaptor exports a common interface to the Service platform to manage computational and storage resource, deploy and manage services, provide necessary instance information for the monitoring and management facilities of the service platform.
Currently, available wrapper implementation are:
* OpenStack Compute Wrapper
* OVS Network Wrapper

### Functions
The VIM Adaptor implements the following functions:
* VIM Abstraction: The interface exposed to the MANO framework entities is technology independent. It implements methods and APIs to deploy services, retrieve the VIM(s) status and manage resources, independently from the technology used to manage the virtual infrastructure.
* Resource Discovery: The VIM Adaptor exposes information from the VIM in an abstract form to the MANO framework, collecting and fetching information on resource availability and infrastructure status through the message bus API.

### Features
The VIM Adaptor implements the following features:
* Virtual Infrastructure management and configuration: The VIM Adaptor allows the Service Platform Operator to register or deregister a VIMs to be used by the MANO framework to deploy services, list the available VIMs, along with information about their status and their resource availability and configure them.
* Deploy and control the lifecycle Service Instance: The VIM Adaptor allows the Service Platform Orchestrator to deploy a new service instance and its relevant VNFs, trigger its execution and configuration and remove it.