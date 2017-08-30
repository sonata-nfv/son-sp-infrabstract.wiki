
## Add a WIM

Register a WIM to the WIM-Adaptor.

* **topic:** `infrastructure.management.wan.add`
* **data:** `{wim_vendor: String, wim_address: String, username: String, pass: String}``, allowed values for _wim_vendor_ is "VTN" and "MOCK", when one wants a deployment without WAN configuration.
* **return:** `{request_status: String, uuid: String, message: String}`, when _request_status_ is "COMPLETED", _uuid_ fields carries the UUID of the registered WIM and _message_ field is null, when _request_status_ is "ERROR", _message_ field carries a string with the error message, and the _uuid_ field is empty.

## List WIMs

Retrieve a list of the WIMs registered to the WIM-Adaptor.

* **topic:** `infrastructure.management.wan.list`
* **data:** `null`
* **return:** `[{uuid: String, name: String, attached_vims: [Strings]}]`

## Link VIM to WIM
Store in the WIM repository the connection information of a NFVI-PoP (i.e. Compute VIM) to a specific WIM. 

* **topic:** `infrastructure.management.wan.attach`
* **data:** `{wim_uuid: String, vim_uuid: String, vim_address: String}`
* **return:** `{request_status: String, message: String}`, when _request_status_ is "COMPLETED", _message_ field is empty, when _request_status_ is "ERROR", _message_ field carries a string with the error message.

## Configure WAN for service instance

Configure the WAN to allow traffic flow defined by the pair (''ingress_nap'',''egress_nap'') to be steered through the NFVI-PoP where VNFs of the relevant service instance are deployed.

* **topic:** `infrastructure.service.wan.configure`
* **data:** `{service_instance_id: String, vim_list: [{uuid: String, order:int}], nap:{ingresses: [{location: String, nap: String}], egresses: [{location: String, nap: String}] }}`
* **return:** `{request_status: String, message: String}`, when _request_status_ is "COMPLETED", _message_ field is empty, when _request_status_ is "ERROR", message field carries a string with the error message.

## Deconfigure WAN for service instance

Remove the WAN configuration associated with a Network Service instance.

* **topic:** `infrastructure.service.wan.deconfigure`
* **data:** `{service_instance_id: [String]}`
* **return:** `{request_status: String, message: String}`, when _request_status_ is "COMPLETED", _message_ field is empty, when _request_status_ is "ERROR", message field carries a string with the error message.