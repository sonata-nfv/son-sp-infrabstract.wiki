# Infrastructure Abstraction 
In the SONATA Service Platform the Infrastructure Abstraction plays the role of an abstraction layer between the [MANO framework](https://github.com/sonata-nfv/son-mano-framework/wiki) and the underlying (virtualised) infrastructure.
The Infrastructure Abstraction allows the MANO's entities to interact with the infrastructure, regardless of the specific technology used to manage it. It exposes interfhttps://github.com/sonata-nfv/son-sp-infrabstract/wiki/Vim-Emulator-Wrapper-Development-and-Test-Setupaces to manage service and VNF instances, retrieve monitoring information about the infrastructure status, reserve resources for services deployment, configure networking aspects.
It is composed of two main modules, the Virtual Infrastructure Manager Adaptor (VIM Adaptor) and the WAN infrastructure Manager Adaptor (WAN Adaptor). The VIM Adaptor is responsible for exposing an interface to interact with one or more VIMs, managing computational, network or storage resource in one or more NVFi Points of Presence to the Sonata MANO framework. The WIM Adaptor allows the service platform to manage network resources connecting different NFVi-PoPs in a vendor agnostic fashion, in order to provide connectivity to the deployed services.
## Documentation 
### VIM Adaptor
1. [Introduction](https://github.com/sonata-nfv/son-sp-infrabstract/wiki/VIM-Adaptor)
2. [Architecture](https://github.com/sonata-nfv/son-sp-infrabstract/wiki/VIM-Adaptor-Architecture)
3. [API Reference](https://github.com/sonata-nfv/son-sp-infrabstract/wiki/VIM-Adaptor-API-Reference)
4. [Usage and examples](https://github.com/sonata-nfv/son-sp-infrabstract/wiki/VIM-Adaptor-Usage)
### WIM Adaptor
1. [Introduction](https://github.com/sonata-nfv/son-sp-infrabstract/wiki/WIM-Adaptor)
2. [Architecture](https://github.com/sonata-nfv/son-sp-infrabstract/wiki/WIM-Adaptor-Architecture)
3. [API Reference](https://github.com/sonata-nfv/son-sp-infrabstract/wiki/WIM-Adaptor-API-Reference)
4. [Usage and examples](https://github.com/sonata-nfv/son-sp-infrabstract/wiki/WIM-Adaptor-Usage)
### Infrastructure Utilities
1. [SONATA SFC Agent](https://github.com/sonata-nfv/son-sp-infrabstract/wiki/SONATA-SFC-Agent)
2. [SONATA WIM](https://github.com/sonata-nfv/son-sp-infrabstract/wiki/SONATA-WIM)
### Installation
1. [Infrastructure Abstraction Build and Installation](https://github.com/sonata-nfv/son-sp-infrabstract/wiki/Infrastructure-Abstraction-Build-and-Installation)
### Vim Emulator Wrapper
1. [Development and Test Setup](https://github.com/sonata-nfv/son-sp-infrabstract/wiki/Vim-Emulator-Wrapper-Development-and-Test-Setup)