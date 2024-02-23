Typesense will automatically sync from Google Cloud Firestore and will be used to handle searching through the transcripts. 

Upon a successful search, the result looks something like this:
```json
{
    "facet_counts": [],
    "found": 1,
    "hits": [
      {
        "document": {
          "id": "0",
          "timestamps": [
            0,
            5,
            10,
            15
          ],
          "transcripts": [
            "What's up guys! We're back",
            "with another Minecraft video",
            "and today, we're playing Hunger",
            "Games blah blah blah"
          ],
          "video_id": "video 1"
        },
        "highlight": {
          "transcripts": [
            {
              "matched_tokens": [],
              "snippet": "What's up guys! We're back"
            },
            {
              "matched_tokens": [
                "Minecraft"
              ],
              "snippet": "with another <mark>Minecraft</mark> video"
            },
            {
              "matched_tokens": [],
              "snippet": "and today, we're playing Hunger"
            },
            {
              "matched_tokens": [],
              "snippet": "Games blah blah blah"
            }
          ]
        },
        "highlights": [
          {
            "field": "transcripts",
            "indices": [
              1
            ],
            "matched_tokens": [
              [
                "Minecraft"
              ]
            ],
            "snippets": [
              "with another <mark>Minecraft</mark> video"
            ]
          }
        ],
        "text_match": 578730123365187705,
        "text_match_info": {
          "best_field_score": "1108091338752",
          "best_field_weight": 15,
          "fields_matched": 1,
          "score": "578730123365187705",
          "tokens_matched": 1
        }
      }
    ],
    "out_of": 2,
    "page": 1,
    "request_params": {
      "collection_name": "transcripts",
      "per_page": 10,
      "q": "minecraft"
    },
    "search_cutoff": false,
    "search_time_ms": 0
}
```

The backend will parse this return and send a modified, more useful version to the frontend, which will look as follows:
```json
{
    "hits": [
        // first document where matches are found
        {
            "video_id": "",
            "title": "",
            "channel_id": "",
            "channel_name": "",
            "matches": [
                { "snippet": "", "timestamp": 0},
                { "snippet": "", "timestamp": 0},
                { "snippet": "", "timestamp": 0},
            ]
        }
        // more documents can go here
    ]
}
```