This model is used by the [Queue Entry](Queue-Entry) model.

## Properties
**Some properties may be unavailable depending on the request.**

Property                 | Type                       | Description
------------------------ | -------------------------- | -------------------------------------------------------------
availability_notes       | String                     | Information regarding the medias availability
available                | Boolean                    | Whether or not the media is available
available_time           | Timestamp                  | When the media becomes/became available
bif_url                  | String                     |
class                    | String                     |
clip                     | Boolean                    | Whether or not the media is a clip
collection_id            | Integer                    | The ID of the collection the media belongs to
collection_name          | String                     | The name of the collection the media belongs to
created                  | Timestamp                  | A timestamp of when the media was created
description              | String                     | A description of the media
duration                 | Integer                    | The duration of the media in seconds
episode_number           | String                     | The episode number
free_available           | Boolean                    | Whether or not the media is available for free
free_available_time      | Timestamp                  | When the media becomes/became available for free
free_unavailable_time    | Timestamp                  | When the media becomes/became unavailable for free
media_id                 | Integer                    | The ID of the media
media_type               | String                     | What type the media is
name                     | String                     | The name of the media
playhead                 | Integer                    | The playhead of the media in seconds
premium_available        | Boolean                    | Whether or not the media is available for premium members
premium_available_time   | Timestamp                  | When the media becomes/became available for premium members
premium_only             | Boolean                    | Whether or not the media is available to premium members only
premium_unavailable_time | Timestamp                  | When the media becomes/became unavailable for premium members
screenshot_image         | [Image Set](Image-Set)     | A screenshot of the media
series_id                | Integer                    | The ID of the series the media belongs to
series_name              | String                     | The name of the series the media belongs to
stream_data              | [Stream Data](Stream-Data) |
unavailable_time         | Timestamp                  | When the media becomes/became available
url                      | String                     | The URL to the media on crunchyroll.com
