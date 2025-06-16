---
title: Read Connector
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
A Read Connector brings data into the Ascend platform. It has responsibilities including listing partitions, reading data, and managing the refresh schedule for checking for new data.

```python
from ascend.client import Client
from ascend.model import ReadConnector

client = Client('trial.ascend.io')
rc = client.get_component(
  'Getting_Started_with_Ascend',
  'Tutorial',
  'Green_Cab')
rc = ReadConnector(
  'Getting_Started_with_Ascend',
  'Tutorial',
  'Green_Cab',
  session=client.get_session())
```
