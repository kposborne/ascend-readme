---
title: Transform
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
A Transform enables users in Ascend to join, aggregate, and manipulate their data in any way that they see fit. Each transform offers an independent view into the data itself, associated metadata, and also metrics concerning performance and lineage.

```python
from ascend.client import Client
from ascend.model import Transform

client = Client('trial.ascend.io')
t = client.get_component(
  'Getting_Started_with_Ascend',
  'Tutorial',
  'Green_Cab_Transform')
t = Transform(
  'Getting_Started_with_Ascend',
  'Tutorial',
  'Green_Cab_Transform',
  session=client.get_session())
```
