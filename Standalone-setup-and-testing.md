<!--Links to this doc:
- /son-sp-infrabstract/vim-adaptor/adaptor/src/test/java/sonata/kernel/vimadaptor/VIMEmuIntegrationTest.java:class-javadoc
-->

# Standalone execution of son-sp-infraabstract and vim-emu
## Prerequisites
On Ubuntu 16.04:
* [Java9](http://www.webupd8.org/2015/02/install-oracle-java-9-in-ubuntu-linux.html)
* Maven: `sudo apt-get install maven`
## Set up environment
1. Create configuration files on host system:

`/etc/son-mano/postgres.config`
```
{
    "repo_host": "127.0.0.1",
    "repo_port": "5432",
    "user": "sonatatest",
    "pass": "sonata",
}
```
`/etc/son-mano/broker.config`
```
{
    "broker_url": "",
    "exchange": ""
}
```
2. Start the database:
`docker run -d -p 5432:5432 --name son-postgres -e POSTGRES_DB=gatekeeper -e POSTGRES_USER=sonatatest -e POSTGRES_PASSWORD=sonata ntboes/postgres-uuid`
3. Start vim-emu
`sudo docker run --name vim-emu -p 5001:5001 -it --rm --privileged --pid='host' -v /var/run/docker.sock:/var/run/docker.sock vim-emu-img /bin/bash` 
4. Execute `python examples/osm_default_daemon_topology_2_pop.py` in vim-emu docker container

For further information consult [vim-emu wiki](https://osm.etsi.org/wikipub/index.php/VIM_emulator)
## Execute tests
Now, everything is ready for executing tests.
For example, you can execute the VIMEmuIntegrationTest:
1. Clone repo and start maven workflow producing JARs
2. Invoke VIMEmuIntegrationTest:

`son-sp-infrabstract/vim-adaptor/adaptor$ mvn -Dtest=VIMEmuIntegrationTest test`