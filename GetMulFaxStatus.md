See the official [Get_Multifaxstatus](https://www.srfax.com/api-page/get_multifaxstatus/) docs for more info.

***

This method accepts a slice of string composed of one or more `FaxDetailsID`, example:

```go
resp, err := client.GetMulFaxStatus([]string{"383725982", "389090496", "389090924"})
if err != nil {
	log.Fatalln(err)
}
srfax.PP(resp)
```

Output:

```json{
  "Status": "Success",
  "Result": [
    {
      "Pages": "1",
      "EpochTime": "1519187603",
      "Duration": "1",
      "Size": "27136",
      "FileName": "20180220203323_69|383725982",
      "SentStatus": "Sent",
      "DateQueued": "Feb 20/18 10:33 PM",
      "DateSent": "Feb 20/18 10:33 PM",
      "ToFaxNumber": "16476892276",
      "RemoteID": "",
      "ErrorCode": "",
      "AccountCode": ""
    },
    {
      "Pages": "1",
      "EpochTime": "1521426532",
      "Duration": "17",
      "Size": "28730",
      "FileName": "20180318192819_64|389090496",
      "SentStatus": "Sent",
      "DateQueued": "Mar 18/18 09:28 PM",
      "DateSent": "Mar 18/18 09:28 PM",
      "ToFaxNumber": "16476892276",
      "RemoteID": "",
      "ErrorCode": "",
      "AccountCode": ""
    },
    {
      "Pages": "1",
      "EpochTime": "1521427316",
      "Duration": "17",
      "Size": "28730",
      "FileName": "20180318194056_58|389090924",
      "SentStatus": "Sent",
      "DateQueued": "Mar 18/18 09:40 PM",
      "DateSent": "Mar 18/18 09:41 PM",
      "ToFaxNumber": "16476892276",
      "RemoteID": "",
      "ErrorCode": "",
      "AccountCode": ""
    }
  ]
}
```