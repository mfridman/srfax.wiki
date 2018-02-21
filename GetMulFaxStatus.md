See the official [Get_Multifaxstatus](https://www.srfax.com/api-page/get_multifaxstatus/) docs for more info.

***

This method accepts a single string composed of one or more `FaxDetailsID` separated by pipes, e.g., "383721942|383431056|383721676"

```go
// setup a client
client, err := srfax.NewClient(srfax.ClientCfg{ID: id, Pwd: pwd})
if err != nil {
	log.Fatalln(err)
}

resp, err := client.GetMulFaxStatus("383721942|383431056|383721676")
if err != nil {
	log.Fatalln(err)
}

srfax.PP(resp)
```

Output:

```json
{
  "Status": "Success",
  "Result": [
    {
      "Pages": "1",
      "EpochTime": "",
      "Duration": "1",
      "Size": "21320",
      "FileName": "20180219212120-5280-1_1|383431056",
      "SentStatus": "In Progress",
      "DateQueued": "Feb 19/18 11:21 PM",
      "DateSent": "",
      "ToFaxNumber": "6476892276",
      "RemoteID": "",
      "ErrorCode": "",
      "AccountCode": ""
    },
    {
      "Pages": "1",
      "EpochTime": "",
      "Duration": "15",
      "Size": "7236",
      "FileName": "20180220191046-3064-7_1|383721676",
      "SentStatus": "In Progress",
      "DateQueued": "Feb 20/18 09:10 PM",
      "DateSent": "",
      "ToFaxNumber": "6476892276",
      "RemoteID": "6476892276",
      "ErrorCode": "",
      "AccountCode": ""
    },
    {
      "Pages": "1",
      "EpochTime": "1519183007",
      "Duration": "1",
      "Size": "27152",
      "FileName": "20180220191647_45|383721942",
      "SentStatus": "Sent",
      "DateQueued": "Feb 20/18 09:16 PM",
      "DateSent": "Feb 20/18 09:16 PM",
      "ToFaxNumber": "16476892276",
      "RemoteID": "",
      "ErrorCode": "",
      "AccountCode": ""
    }
  ]
}
```