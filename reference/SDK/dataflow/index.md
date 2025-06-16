---
title: Dataflow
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
A Dataflow represents a dependency graph of Components which can be all sorts of Connectors and Transforms.

```python
from ascend.client import Client
from ascend.model import Dataflow

client = Client('trial.ascend.io')
df = client.get_dataflow('Getting_Started_with_Ascend', 'Tutorial')
# df = Dataflow('Getting_Started_with_Ascend', 'Tutorial', session=client.get_session())
```
