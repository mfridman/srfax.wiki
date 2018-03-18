See the official [Retrieve_Fax](https://www.srfax.com/api-page/retrieve_fax/) docs for more info.

***

Only a single SRFax job can be retrieved (downloaded) at a time. The download format can be specified with options as either PDF or TIFF; defaults to account settings if unspecified.

An example of retrieving an Inbox (inbound) item, see comments for more details:

```go
opts := srfax.RetrieveOptions{
	FaxFormat: "PDF",
}

resp, err := client.RetrieveFax("383726044", "IN", opts)
if err != nil {
	log.Fatalln(err)
}

// *RetrieveResp has convenience method to decode 
// the base64-encoded Result string into []byte
data, err := resp.DecodeResult()
if err != nil {
	log.Fatalln(err)
}

// write out data to a file
if err := ioutil.WriteFile("sample.pdf", data, 0644); err != nil {
	log.Fatalln(err)
}
```

