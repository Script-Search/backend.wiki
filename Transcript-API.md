This folder will be responsible for the Transcript API.  
Once Typesense completes its search, this API will translate its results into a JSON package to send to the front-end and display to the user.  
The package has the following information in it:
```json
{
    "channel_id": "string",
    "duration": "int32",
    "upload_date": "int64",
    "title": "string",
    "transcript": "string[]",
    "timestamp": "int64[]"
}
```
