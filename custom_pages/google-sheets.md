---
title: Google Sheets
fullscreen: false
hidden: true
metadata:
  title: ''
  description: ''
---
[block:api-header]
{
  "title": "Build new Google Sheets Read Connection"
}
[/block]
## Prerequisites
  * Google Sheets API Access credentials (JSON) [https://denisluiz.medium.com/python-with-google-sheets-service-account-step-by-step-8f74c26ed28e](Ref)
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/be59ae5-Screenshot_2021-03-11_at_7.12.12_PM.png",
        "Screenshot 2021-03-11 at 7.12.12 PM.png",
        2880,
        1584,
        "#f4eeee"
      ],
      "caption": "Figure 1"
    }
  ]
}
[/block]
  ## Create new S3 connection
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/a5c349d-Screenshot_2021-03-11_at_7.41.04_PM.png",
        "Screenshot 2021-03-11 at 7.41.04 PM.png",
        1216,
        724,
        "#f4f6f8"
      ],
      "caption": "Figure 2"
    }
  ]
}
[/block]
In Figure 2 above:
* **Connection Name (required)**: The name to identify this connection with, such as *Sheets Read Connection
* **Required Credentials (required)**: If de-selected, only the publicly accessible buckets can be accessed.
* **Choose Credentials (required)**: Choose from existing credentials or create new credential (in JSON) for connecting to Google Sheets if 'Required Credentials' checkbox is selected.

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/2e71083-Screenshot_2021-03-11_at_7.46.09_PM.png",
        "Screenshot 2021-03-11 at 7.46.09 PM.png",
        1320,
        1136,
        "#f6f6f6"
      ],
      "caption": "Figure 3"
    }
  ]
}
[/block]
In Figure 3 above, create new credentials if required Credentials checkbox was selected and you do not want to select from the already created ones. 
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/f3ab065-Screenshot_2021-03-11_at_9.27.58_PM.png",
        "Screenshot 2021-03-11 at 9.27.58 PM.png",
        1002,
        580,
        "#f4f4f5"
      ],
      "caption": "Figure 4"
    }
  ]
}
[/block]
In Figure 4 above use *TEST CONNECTION* button to check whether Google Sheets credentials are correctly configured and If *SUCCESS*, click *CREATE AND USE CONNECTION*.

## Create New Read Connector
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/ea5aca1-Screenshot_2021-03-11_at_9.39.53_PM.png",
        "Screenshot 2021-03-11 at 9.39.53 PM.png",
        1476,
        1016,
        "#f9f9f9"
      ],
      "caption": "Figure 5"
    }
  ]
}
[/block]
The first thing on the top (Figure 5 above) is a highlighted box with the Google Sheets connection, with an *EDIT* button which can use to modify the connection.

** CONNECTOR INFO **

  * **Name (required)**: The name to identify this connector with.
  * **Description (optional)**: Description of what data this connector will read.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/e8bf52f-Screenshot_2021-03-11_at_9.45.05_PM.png",
        "Screenshot 2021-03-11 at 9.45.05 PM.png",
        1216,
        376,
        "#f7f9f9"
      ],
      "caption": "Figure 6"
    }
  ]
}
[/block]
## Connector Configuration

  * **BROWSE CONNECTION**: Click this button to explore resource and locate assets to ingest. This will give you access to the Google Sheets in a modal dialog (Figure 7 below), where you can navigate to the desired spreadsheet to be imported. Select the spreadsheet you want to ingest and press confirm.
  * **SHEET TITLE** (optional): If a certain sheet needs to be ingested, put its name here.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/bea18b9-Screenshot_2021-03-11_at_9.45.54_PM.png",
        "Screenshot 2021-03-11 at 9.45.54 PM.png",
        2188,
        1358,
        "#fdfdfd"
      ],
      "caption": "Figure 7"
    }
  ]
}
[/block]
## Generate Schema

Once you click on the **GENERATE SCHEMA** button, the parser will create a schema and a data preview will be populated as in the image below.

* **Add schema column**: Add a custom column to the generated schema
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/b09dfc2-Screenshot_2021-03-11_at_10.07.05_PM.png",
        "Screenshot 2021-03-11 at 10.07.05 PM.png",
        1642,
        934,
        "#f6f6f6"
      ],
      "caption": "Figure 8"
    }
  ]
}
[/block]
## Refresh Schedule

The refresh schedule specifies how often Ascend checks the data location to see if there's new data. Ascend will automatically kick off the corresponding big data jobs once new or updated data is discovered.

## Processing Priority (optional)

When resources are constrained, Processing Priority will be used to determine which components to schedule first. 

Higher priority numbers are scheduled before lower ones. Increasing the priority on a component also causes all its upstream components to be prioritized higher. Negative priorities can be used to postpone work until excess capacity becomes available.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/e3c3bb9-Ascend_Processing_priority.png",
        "Ascend Processing priority.png",
        224,
        123,
        "#f4f6f6"
      ],
      "caption": "Figure 9"
    }
  ]
}
[/block]