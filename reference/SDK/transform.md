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
[block:code]
{
  "codes": [
    {
      "code": "from ascend.client import Client\nfrom ascend.model import Transform\n\nclient = Client('trial.ascend.io')\nt = client.get_component(\n  'Getting_Started_with_Ascend',\n  'Tutorial',\n  'Green_Cab_Transform')\nt = Transform(\n  'Getting_Started_with_Ascend',\n  'Tutorial',\n  'Green_Cab_Transform',\n  session=client.get_session())",
      "language": "python"
    }
  ],
  "sidebar": true
}
[/block]