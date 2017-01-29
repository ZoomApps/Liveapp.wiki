# Inserting a Record

## **Insert** ( rec, cache, ignoreExisting )

**rec** - RecordSetInfo - Record to insert  
**cache** - Collection - (Optional) Table cache to use. If not specified, caching will not be used  
**ignoreExisting** - Boolean - (Optional) If the record already exists, don't display the error message  

### Example Usage

``` vbnet
'Setup data source.
Dim data As New RecordData(GetTransaction, GetLicense)

'Initiate a new record.
Dim rs As New RecordSetInfo("Student")
data.Init(rs)

'Set the column values.
rs.SetValue("First Name", "John")
rs.SetValue("Last Name", "Doe")

'Insert the record. Use the global table cache to speed it up.
data.Insert(rs, GetTableCache)
```