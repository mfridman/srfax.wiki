See the official [Queue_fax](https://www.srfax.com/api-page/queue_fax/) docs for more info.

***

### Working example:

The `client.QueueFax` method takes 2 mandatory arguments, a `[]File` and `QueueCfg`. You can pass `nil` as an argument to `[]File`, but it must be accompanied by `QueueOptions` with a valid `CoverPage`, see [example](#sending-a-cover-page-only-no-file) further down for cover page only example.

#### Sending a file
```go
// setup a client
client, err := srfax.NewClient(srfax.ClientCfg{ID: id, Pwd: pwd})
if err != nil {
	log.Fatalln(err)
}

// all QueueCfg fields are mandatory
cfg := srfax.QueueCfg{
	CallerID:    senderNumber,             // sender's fax number, must be 10 digits
	SenderEmail: "mf192@icloud.com",       // sender's email address
	FaxType:     "SINGLE",                 // SINGLE|BROADCAST
	ToFaxNumber: []string{receiverNumber}, // receiver's fax number(s), must be 11 digits
}

filename := "sample.pdf" // must contain an extension

by, err := ioutil.ReadFile(filename)
if err != nil {
	log.Fatalln(err)
}

// encode the contents of the file as base64
encoded := base64.StdEncoding.EncodeToString(by)

// here we are sending a single file, but it is still wrapped inside a Files slice
files := srfax.Files{
	{filename, encoded},
}

resp, err := client.QueueFax(files, cfg)
if err != nil {
	log.Fatalln(err)
}

srfax.PP(resp) // pretty print response to terminal
```
#### Sending a cover page only (no file)

```go
// all QueueCfg fields are mandatory
cfg := srfax.QueueCfg{
	CallerID:    senderNumber,             // sender's fax number, must be 10 digits
	SenderEmail: "mf192@icloud.com",       // sender's email address
	FaxType:     "SINGLE",                 // SINGLE|BROADCAST
	ToFaxNumber: []string{receiverNumber}, // receiver's fax number, must be 11 digits
}

opts := srfax.QueueOptions{
	CoverPage: "Standard",
}

resp, err := client.QueueFax(nil, cfg, opts)
if err != nil {
	log.Fatalln(err)
}

srfax.PP(resp) // pretty print response to terminal
```

Output:

The Result field, if successful, will contain a `FaxDetailsID`, i.e., a unique fax job ID.

```json
{
  "Status": "Success",
  "Result": "383721600"
}
```