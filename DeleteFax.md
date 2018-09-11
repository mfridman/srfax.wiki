See the official [Delete_Fax](https://www.srfax.com/api-page/delete_fax/) docs for more info.

***

This method takes a variadic number of fax identifiers, where identifiers can be fax details id (FaxDetailsID) or fax file name (FaxFileName). It is safe to mix identifiers.

The SRFax operation will delete anything so long as a valid FaxDetailsID exists (this is just how the API works), see [ticket #5](https://github.com/mfridman/srfax/issues/5) for more info.

In the example below we're deleting 2 inbound (received) faxes from the inbox. The direction of the fax is mandatory:

- `srfax.Inbound` (received, incoming) obtained from [GetFaxInbox](https://github.com/mfridman/srfax/wiki/GetFaxInbox)

- `srfax.Outbound` (sent, outgoing) obtained from [GetFaxOutbox](https://github.com/mfridman/srfax/wiki/GetFaxOutbox)

```go
resp, err := client.DeleteFax(srfax.Inbound, "389090900", "20180318193724_53|389090790")
if err != nil {
	log.Fatalln(err)
}

srfax.PP(resp) // pretty print the output
```

Output:

The output seems to ALWAYS return success. If you pass in a fake FaxDetailsID it'll return success. If you pass in a correct FaxDetailsID and the item gets deleted you'll receive success. If you re-run the exact same operation it'll return success, ¯\_(ツ)_/¯

```json
{
  "Status": "Success",
  "Result": ""
}
```