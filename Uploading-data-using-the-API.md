While data providers can use the web interface of the Data Lake to upload data, you will probably want to upload your data regularly using the Data Lake.

# Streams

**Streams** are used to group full dumps and subsequent incremental updates and deletes together. Each organization can have many associated streams, but only one default stream. The default stream indicates the current active dump for a given organization, used in other parts of the Data Lake (e.g. harvesting and statistics). You can create new streams from your organization page; only the stream name is required.

# Uploading a new "full dum"

## API documentation 

| Method | URL template (replace $ORG_CODE with your organization code) | Description |
| ---- | ---- | --- |
| POST | https://pod.stanford.edu/organizations/$ORG_CODE/uploads | Upload a file or files to the default stream, or a given stream |
| --- | --- | --- |


