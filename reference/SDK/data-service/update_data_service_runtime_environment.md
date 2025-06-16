---
title: update_data_service_runtime_environment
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

update runtime environment of a data service

Returns: [DataServiceRuntimeEnvironmentResponse](#ascendprotosapiapi_pb2dataserviceruntimeenvironmentresponse)

#### Parameters

| Name              | Type                                                        | Description                                       | Required |
| ----------------- | ----------------------------------------------------------- | ------------------------------------------------- | -------- |
| data\_service\_id | string                                                      | data service id.                                  | True     |
| body              | [Environment](#ascendprotosfunctionfunction_pb2environment) | default runtime environment for the data service. | True     |
