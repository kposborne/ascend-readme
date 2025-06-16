---
title: update_dataflow_data_plane_config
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

update data plane configuration of a dataflow

Returns: [DataflowDataPlaneConfigResponse](#ascendprotosapiapi_pb2dataflowdataplaneconfigresponse)

#### Parameters

| Name              | Type                                                                      | Description                         | Required |
| ----------------- | ------------------------------------------------------------------------- | ----------------------------------- | -------- |
| data\_service\_id | string                                                                    | data service id.                    | True     |
| dataflow\_id      | string                                                                    | dataflow id.                        | True     |
| body              | [DataPlaneConfig](#ascendprotosenvironmentenvironment_pb2dataplaneconfig) | data plane config for the dataflow. | True     |
