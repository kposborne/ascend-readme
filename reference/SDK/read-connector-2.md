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
[block:code]
{
  "codes": [
    {
      "code": "from ascend.client import Client\nfrom ascend.model import ReadConnector\n\nclient = Client('trial.ascend.io')\nrc = client.get_component(\n  'Getting_Started_with_Ascend',\n  'Tutorial',\n  'Green_Cab')\nrc = ReadConnector(\n  'Getting_Started_with_Ascend',\n  'Tutorial',\n  'Green_Cab',\n  session=client.get_session())",
      "language": "python"
    }
  ],
  "sidebar": true
}
[/block]