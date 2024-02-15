This will handle searching through the transcripts.  
Its results will be placed in a Firebase Database where the [Transcript API](https://github.com/Script-Search/CSCE-482-ScriptSearch/wiki/Transcript-API) can parse the information.

An example package it sends:
```json
{
	"document": {
		"channel_id": "jawed",
		"duration": 19,
		"genre": "Entertainment",
		"id": "jNQXAC9IVRw",
		"title": "Me at the zoo",
		"transcript": "All right, so here we are, in front of the elephants the cool thing about these guys is that they have really... really really long trunks and that's cool (baaaaaaaaaaahhh!!) and that's pretty much all there is to say All right, so here we are, in front of the elephants the cool thing about these guys is that they have really... really really long trunks and that's cool (baaaaaaaaaaahhh!!) and that's pretty much all there is to say",
		"upload_date": 1114313512
	},
	"highlight": {
		"transcript": {
			"matched_tokens": ["elephant"],
			"snippet": "in front of the <mark>elephant</mark>s the cool thing about"
		}
	},
	"highlights": [
		{
			"field": "transcript",
			"matched_tokens": ["elephant"],
			"snippet": "in front of the <mark>elephant</mark>s the cool thing about"
		}
	],
	"text_match": 578730089005449337,
	"text_match_info": {
		"best_field_score": "1108074561536",
		"best_field_weight": 15,
		"fields_matched": 1,
		"score": "578730089005449337",
		"tokens_matched": 1
	}
}
```