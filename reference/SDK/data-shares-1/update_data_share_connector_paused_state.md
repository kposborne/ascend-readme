---
title: update_data_share_connector_paused_state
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

pause or unpause a data share connector

Returns: [PausedStateResponse](#ascendprotosapiapi_pb2pausedstateresponse)

#### Parameters

| Name            | Type                                                                                       | Description                                         | Required |
| --------------- | ------------------------------------------------------------------------------------------ | --------------------------------------------------- | -------- |
| data_service_id | string                                                                                     | Data service id.                                    | True     |
| dataflow_id     | string                                                                                     | Dataflow id.                                        | True     |
| id              | string                                                                                     | Component id.                                       | True     |
| body            | [UpdatePausedStateRequest.Options](#ascendprotosapiapi_pb2updatepausedstaterequestoptions) |                                                     | True     |
| paused          | boolean                                                                                    | Set to true to pause, or false(default) to unpause. | False    |