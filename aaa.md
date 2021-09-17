{
  "analysisInfo": {
    "DataLevel": "LOT",
    "GoodLotGroups": {
      "additionalProp1": {
        "key": 0,
        "Name": "string",
        "Description": "string",
        "GroupType": "string",
        "DataLevel": "string",
        "ProcessArea": "string",
        "Lots": [
          {
            "QualityType": "string",
            "RootLotId": "string",
            "LotId": "string",
            "WaferId": "string",
            "ChipXPosition": 0,
            "ChipYPosition": 0,
            "EventTime": "2021-09-17T05:42:35.697Z",
            "LotCreateTime": "2021-09-17T05:42:35.697Z"
          }
        ]
      },
      "additionalProp2": {
        "key": 0,
        "Name": "string",
        "Description": "string",
        "GroupType": "string",
        "DataLevel": "string",
        "ProcessArea": "string",
        "Lots": [
          {
            "QualityType": "string",
            "RootLotId": "string",
            "LotId": "string",
            "WaferId": "string",
            "ChipXPosition": 0,
            "ChipYPosition": 0,
            "EventTime": "2021-09-17T05:42:35.697Z",
            "LotCreateTime": "2021-09-17T05:42:35.697Z"
          }
        ]
      },
      "additionalProp3": {
        "key": 0,
        "Name": "string",
        "Description": "string",
        "GroupType": "string",
        "DataLevel": "string",
        "ProcessArea": "string",
        "Lots": [
          {
            "QualityType": "string",
            "RootLotId": "string",
            "LotId": "string",
            "WaferId": "string",
            "ChipXPosition": 0,
            "ChipYPosition": 0,
            "EventTime": "2021-09-17T05:42:35.697Z",
            "LotCreateTime": "2021-09-17T05:42:35.697Z"
          }
        ]
      }
    },
    "BadLotGroup": {
      "key": 0,
      "Name": "string",
      "Description": "string",
      "GroupType": "string",
      "DataLevel": "string",
      "ProcessArea": "string",
      "Lots": [
        {
          "QualityType": "string",
          "RootLotId": "string",
          "LotId": "string",
          "WaferId": "string",
          "ChipXPosition": 0,
          "ChipYPosition": 0,
          "EventTime": "2021-09-17T05:42:35.697Z",
          "LotCreateTime": "2021-09-17T05:42:35.697Z"
        }
      ]
    }
  },
  "processArea": "string",
  "stepSeqs": [
    "string"
  ]
}


FROM python:3.8-slim

ENV LD_LIBRARY_PATH /opt/oracle/instantclient_21_3

ADD instantclient-basic-linux.x64-21.3.0.0.0.tar.gz /opt/oracle

RUN apt-get update && apt-get install libaio1 && apt-get clean && rm -fr /var/lib/apt/lists/* /var/log/*