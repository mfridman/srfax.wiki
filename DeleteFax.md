See the official [Delete_Fax](https://www.srfax.com/api-page/delete_fax/) docs for more info.

***

This method takes a slice of FaxDetailsID or FaxFileName, okay to mix the two. I've noticed the SRFax operation will delete anything so long as a valid FaxDetailsID exists, see [ticket #5](https://github.com/mfridman/srfax/issues/5) for more info.

In the example below we're deleting 2 inbound faxes based on their FaxDetailsID. The direction of the fax is mandatory:

"IN", inbound, fax ID's can be retrieved by running [GetFaxInbox](https://github.com/mfridman/srfax/wiki/GetFaxInbox), and "OUT", outbound, faxes can be retrieved through [GetFaxOutbox](https://github.com/mfridman/srfax/wiki/GetFaxOutbox).

```go
// setup a client
client, err := srfax.NewClient(srfax.ClientCfg{ID: id, Pwd: pwd})
if err != nil {
	log.Fatalln(err)
}

resp, err := client.DeleteFax([]string{"383721942", "383431056"}, "IN")
if err != nil {
	log.Fatalln(err)
}

srfax.PP(resp)
```

Output:

The output seems to ALWAYS return success. If you pass in a fake FaxDetailsID it'll return success. If you pass in a correct FaxDetailsID and the item gets deleted you'll receive success. If you re-run the exact same operation it'll return success, etc.

```json
{
  "Status": "Success",
  "Result": ""
}
```