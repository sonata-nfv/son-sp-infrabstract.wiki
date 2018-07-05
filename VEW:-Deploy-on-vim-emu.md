# Deploy a network service on vim-emu with sonata
As son-sp-infraabstract, the abstraction layer between vim and service platform, now supports vim-emu's rest interface, we can use this to deploy services. The following paragraphs are covering multiple topics around debugging sp-infraabstract and vim-emu.

## Useful
- [sp-infraabstract git repository](https://github.com/sonata-nfv/son-sp-infrabstract)
- [Service Platform v3.1](https://github.com/sonata-nfv/tng-devops/tree/v3.1)
- [vim-emu](https://osm.etsi.org/wikipub/index.php/VIM_emulator)


## Prequisites
- Installed Service Platform v3.1 as described in the readme file
  - ansible-playbook roles/sp.yml -i environments -e "target=(ip or hostname)"
- install vim-emu (& containernet)

## Exchange stock sp-infraabstract container with development version
1. stop or remove the stock "sp-infrabstract"-container: `docker stop son-sp-infrabstract`
2. clone your sp-infraabstract repository
3. (re)build and run your sp-infraabstract, for example by executing the following:
  ```
  img=vim-adaptor
  sudo docker stop $img
  sudo docker rm $img
  sudo docker build -t $img ~/dev/son-sp-infrabstract/vim-adaptor
  sudo docker run -t -d --name vim-adaptor --net tango -p 5005:5005 -e "broker_host=son-broker" -e "repo_host=son-postgres" -e "broker_uri=amqp://guest:guest@son-broker:5672/%2F" vim-adaptor /bin/bash
  sudo docker exec -it $img bash
  ```
4. Remote Debug: If you want to use remote debugging, you can edit the file: `son-sp-infrabstract/vim-adaptor/son-sp-infra`
  - To enable remote debug, change start and restart: `son-sp-infra-start.sh` to `son-sp-infra-debug.sh`
  - The remote debug port (already assigned in the run command a few lines before) can be changed from 5005 by editing the docker run-command and the son-sp-infra-debug.sh

- To run a new version, you simply have to pull the changes and reexecute step 3

## Register vim-emu in sonata
As there are currently some issues with sonata's control panel, registering is done directly by manipulating the database.
The values for WIM are unimportant and can remain unchanged.
For the vim, it is important to keep the value `vendor=VIMEmu` and set the endpoint with considering the format: 
`[ip or hostname]:[port]/[datacenter id]`
For example: `127.0.0.1:5001/dc1`

Other values can remain unchanged.
# WIM
```
sudo docker exec -t son-postgres psql -h localhost -U postgres -d wimregistry -c "INSERT INTO WIM (UUID, TYPE, VENDOR, ENDPOINT, USERNAME, PASS, AUTHKEY, NAME) VALUES ('1234-12345678-12345678-1234', 'WIM', 'MOCK', '172.21.5.4', 'admin', 'admin', null, 'Windriver');"
sudo docker exec -t son-postgres psql -h localhost -U postgres -d wimregistry -c "INSERT INTO ATTACHED_VIM (VIM_UUID, VIM_ADDRESS, WIM_UUID) VALUES ('1111-22222222-33333333-5555','172.21.5.4', '1234-12345678-12345678-1234');"
```
# VIM
```
sudo docker exec -t son-postgres psql -h localhost -U sonatatest -d vimregistry -c "INSERT INTO VIM (UUID, TYPE, VENDOR, ENDPOINT, USERNAME, CONFIGURATION, CITY, COUNTRY, PASS, AUTHKEY, NAME, DOMAIN) VALUES ('1111-22222222-33333333-5555', 'compute', 'VIMEmu', '127.0.0.1', 'atos-etsi', '{\"tenant_ext_net\":\"d18c6fe9-5108-4d5f-a8bb-33861b95f38e\", \"tenant_private_net_id\":\"10.0.0.0\", \"tenant_private_net_length\":8, \"tenant\":\"atos-etsi\", \"tenant_ext_router\":\"eb162b47-a8c7-4fed-b7db-726fa93ab874\"}', 'Windriver', 'etsi', 'atos@etsi', null, 'Windriver','Default');"
sudo docker exec -t son-postgres psql -h localhost -U sonatatest -d vimregistry -c "INSERT INTO VIM (UUID, TYPE, VENDOR, ENDPOINT, USERNAME, CONFIGURATION, CITY, COUNTRY, PASS, AUTHKEY, NAME, DOMAIN) VALUES ('aaaa-bbbbbbbb-cccccccc-eeee', 'network', 'VIMEmu', '127.0.0.1', 'atos-etsi',  '{"compute_uuid":"1111-22222222-33333333-5555"}', 'Windriver', 'Etsi', 'atos@etsi', null,'Windriver-net','Default');"
sudo docker exec -t son-postgres psql -h localhost -U sonatatest -d vimregistry -c "INSERT INTO LINK_VIM (COMPUTE_UUID, NETWORKING_UUID) VALUES ('1111-22222222-33333333-5555', 'aaaa-bbbbbbbb-cccccccc-eeee');"
```
## Onboard a packet
This process is described at the [userguide](https://sonata-nfv.github.io/start_using).

Consider correct [setup](https://github.com/sonata-nfv/son-cli/issues/259)
```
son-access auth
son-access push --upload fw-vtc.son
```

## Deploy on vim
1. Start a suitable topology on vim-emu
2. Open sonataBSS (host:25001)
3. Press the play button and accept

- the console output your sp-infraabstract should indicate, that he received the deployment order
- vim-emu should show the deployed VDUs

