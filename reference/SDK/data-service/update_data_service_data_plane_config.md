---
title: update_data_service_data_plane_config
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
###

update data plane configuration of a data service

Returns: [DataServiceDataPlaneConfigResponse](#ascendprotosapiapi_pb2dataservicedataplaneconfigresponse)

#### Parameters

| Name              | Type                                                                      | Description                             | Required |
| ----------------- | ------------------------------------------------------------------------- | --------------------------------------- | -------- |
| data\_service\_id | string                                                                    | data service id.                        | True     |
| body              | [DataPlaneConfig](#ascendprotosenvironmentenvironment_pb2dataplaneconfig) | data plane config for the data service. | True     |
