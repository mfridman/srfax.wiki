See the official [Update_Viewed_Status](https://www.srfax.com/api-page/update_viewed_status/) docs for more info.

***

Method accepts mandatory ViewedStatusCfg. Either FaxFileName or FaxDetailsID must be supplied, but not both.

If passing FaxFileName, the entire name (including pipe and ID) must be supplied: "20170101230101-1212-21_7|12124720"

The below example is marking job id 383905882 (an inbound item from the inbox, i.e., faxes received) as read.

Direction must be either "IN" or "OUT". Failing to provide a matching ID or Name with the correct direction will return the following error: `Failed: No Fax found for specified direction`

```go
cfg := srfax.ViewedStatusCfg{
	FaxDetailsID: 383905882,
	Direction:    "IN",
	MarkAsViewed: "Y",
}

resp, err := client.UpdateViewedStatus(cfg)
if err != nil {
	log.Fatalln(err)
}
srfax.PP(resp)
```

```json
{
  "Status": "Success",
  "Result": ""
}
```

If using the GUI, the fax item and the Mark Fax as Read button will become "greyed" out.