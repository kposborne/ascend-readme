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
[block:code]
{
  "codes": [
    {
      "code": "from ascend.client import Client\nfrom ascend.model import Dataflow\n\nclient = Client('trial.ascend.io')\ndf = client.get_dataflow('Getting_Started_with_Ascend', 'Tutorial')\n# df = Dataflow('Getting_Started_with_Ascend', 'Tutorial', session=client.get_session())",
      "language": "python"
    }
  ],
  "sidebar": true
}
[/block]