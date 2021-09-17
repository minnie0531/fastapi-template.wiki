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



Redis set Time:  0:00:00.247265
Redis get Time:  0:00:00.203639
Mysql insert Time:  0:00:06.474409
Mysql read  Time:  0:00:04.233475


Redis set Time:  0:00:03.986344
Redis get Time:  0:00:01.481276
Mysql insert Time:  0:00:49.423184
Mysql read  Time:  0:00:24.110973





class OraclInfo:
    def __init__(
        self,
        id=os.getenv("MEMORY_ID"),
        pwd=os.getenv("MEMORY_PW"),
        dsn=os.getenv("MEMORY_DSN"),
    ):
        self.update(id, pwd, dsn)

    def update(self, id, pwd, dsn):
        self.id = id
        self.pwd = pwd
        self.dsn = dsn


def createEngineOracle(cnn):
    dsn = cnn.dsn.replace("jdbc:oracle:thin:@", "")
    con_str = f"oracle+cx_oracle://{cnn.id}:{cnn.pwd}@{dsn}"
    return create_engine(con_str, echo=True)
pd.read_sql_query("SELECT * FROM global_name", engine)



class Redis():
    """
    This class is to confiugre redis infomation and provide get and set data
    """
    def __init__(
        self,
        host=os.getenv("REDIS_HOST"),
        port=os.getenv("REDIS_PORT"),
        pw=os.getenv("REDIS_PW"),
    ):

        if host is None:
            host = "localhost"

        if port is None:
            port = 6379

        self.update(host, port, pw)
        self.connection = redis.StrictRedis(
            host=self.host, port=self.port, db=0, password=self.pw
        )

    def get_connection(self):
        return self.connection

    def update(self, host, port, pw):
        self.host = host
        self.port = port
        self.pw = pw