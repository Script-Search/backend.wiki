# Transcript API

This folder will be responsible for the Transcript API.  
Once Typesense completes its search, this API will translate its results into a JSON package to send to the front-end and display to the user.  
The package has the following information in it:
```json
{
    "channel_id": "string",
    "duration": "int32",
    "genre": "string",
    "title": "string",
    "transcript": "string",
    "upload_date": "int32"
}
```

For example, the search query would be "jNQXAC9IVRw".  
The package would be:
```json
{
    "channel_id": "jawed",
    "duration": 19,
    "genre": "Entertainment",
    "title": "Me at the zoo",
    "transcript": "All right, so here we are, in front of the elephants the cool thing about these guys is that they have really... really really long trunks and that's cool (baaaaaaaaaaahhh!!) and that's pretty much all there is to say All right, so here we are, in front of the elephants the cool thing about these guys is that they have really... really really long trunks and that's cool (baaaaaaaaaaahhh!!) and that's pretty much all there is to say",
    "upload_date": 1114313512
}
```