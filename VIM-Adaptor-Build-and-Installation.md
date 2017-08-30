# Infrastructure Abstraction Build and Installation

## Basic configuration 

Infrastructure Abstraction is developed in Java and packaged as two Docker containers, one for the '''VIM-Adaptor''' and one for the '''WIM-adaptor'''. These two containers use the SP's '''PostgreSQL''' database to store infrastructure related information and the SP's '''RabbitMQ''' message bus is used to exchange messages with the other SP modules, therefore basic configurations are limited to the connectivity parameters to these two entities. What follows is valid for both the VIM-Adaptor and the WIM-Adaptor container. These configuration parameters are stored in relevant configuration files that are passed to the container in the container building phase.

`
{
    "repo_host": "REPOHOST",
    "repo_port": "REPOPORT",
    "user": "REPOUSER",
    "pass": "REPOPASS",
}
`
`
{
    "broker_url": "BROKERURL",
    "exchange": "BROKEREXCHANGE"
}
`
Anyway, those values are more be easily set through the docker environment variables stated below, together with their default values:

`
ENV broker_host broker
ENV broker_port 5672
ENV broker_exchange son-kernel
ENV broker_uri amqp://guest:guest@broker:5672/%2F

ENV repo_host postgres
ENV repo_port 5432
ENV repo_user sonatatest
ENV repo_pass sonata
`
These values are set inside the 'dockerised' configuration files through the following script, also packaged in the container.

`
#!/bin/bash

sed "s#BROKERURL#$broker_uri#" -i /etc/son-mano/broker.config
sed -i "s/BROKEREXCHANGE/$broker_exchange/" /etc/son-mano/broker.config

sed -i "s/REPOHOST/$repo_host/" /etc/son-mano/postgres.config
sed -i "s/REPOPORT/$repo_port/" /etc/son-mano/postgres.config
sed -i "s/REPOUSER/$repo_user/" /etc/son-mano/postgres.config
sed -i "s/REPOPASS/$repo_pass/" /etc/son-mano/postgres.config
`

==== VIMs and WIMs configuration ====

Once the two containers of the abstraction layer are running and configured, there is still no information stored in the Infrastructure repository on the VIMs/WIMs to be used as NFVI. Since this information is more structured and can change at runtime, the IA provides a set of API through which those can be configured. Anyway, the only endpoint that the IA offers is through the message bus, therefore this configuration is facilitated for the users through the Gatekeeper module Gtk_vim and the Sonata GUI, which provide a more user-friendly way of configuring NFVI. The following [[fig:iaconfigflow]] exemplify the minimum configuration steps required to configure a simple NFVI composed by one NFVI PoP and one WIM.

<uml>
@startuml
title IA configuration flow #fig:iaconfigflow

autonumber

actor "SP Operator" as op
participant "son-gui" as gui
participant "gtk-api" as api
participant "son-gtkvim" as gk
participant IA as ia

== WIM ADDING ==
op -> gui: add WIM
gui -> api: add WIM /api/v2/wims {"name",\n"wim_address","username","pass"}
api -> gk: add WIM 
gk -> ia: add WIM 
gk <- ia: WIM uuid
api <- gk: 201 Created
gui <- api: 201 Created {"uuid"}
op <- gui: 200 OK
== WIM LIST ==
op -> gui: list WIMs
gui -> api: GET /api/v2/wims 
api -> gk: List WIMs
gk <-> ia: List WIMs
api <- gk: 201 Created {"request_uuid"}
gui <- api: 201 Created {"request_uuid"}
gui -> api: GET /api/v2/wims/{"request_uuid"} 
api -> gk: List WIMs
api <- gk: 200 OK
gui <- api: 200 OK
op <- gui: WIMs List

== VIM ADDING ==
op -> gui: Add VIM
gui -> api: add VIM /api/v2/vims \n{"compute_configuration":{"tenant_id",\n"vim_address","tenant_ext_net","tenant_ext_router",\n"username","pass"},"networking_configuration":\n"vim_address","username","pass"},\n"name","wim_id","country","city"}
api -> gk: add VIM /vim/compute-resources\n {"vim_type","configuration":{"tenant_ext_router",\n"tenant_ext_net","tenant"},"city","country",\n"vim_address","username","pass"}
gk <-> ia: add VIM Compute
api <- gk: created 201 {"request_uuid"}
api -> gk: List VIM GET /api/v2/vims/{"request_uuid"}
api <- gw: List VIM {"compute_uuid"}
api -> gk: add VIM /vim/network-resources\n {"vim_type","vim_address","username",\n"city","country","pass",\n"configuration":{"compute_uuid"}}
gk <-> ia: add VIM Network
api <- gk: created 201 {"request_uuid"}
gui <- api: 200 OK
op <- gui: 200 OK
== VIM LIST ==
op -> gui: List VIMs
gui -> api: GET /api/v2/vims
api -> gk: List VIMs
gk <-> ia: List VIMs
api <- gk: 201 Created {"request_uuid"}
gui <- api: 201 Created {"request_uuid"}
gui -> api: GET /api/v2/vims/{"request_uuid"} 
api -> gk: List VIMs
api <- gk: 200 OK
gui <- api: 200 OK
op <- gui: VIMs List
@enduml
</uml>
