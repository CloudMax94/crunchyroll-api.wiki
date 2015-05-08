fetches information about a media, collection or series.

Protocol | Method
-------- | ------
HTTP     | GET

## Arguments
You may only specify one of the following inputs.

### media_id
### collection_id
### series_id
## Response
### Media
A [Media](Media) object.

| Available [Media](Media) Properties
| -----------------------------------
| available
| available_time
| class
| description
| duration
| episode_number
| media_id
| media_type
| name
| playhead
| premium_only
| screenshot_image
| series_id
| series_name

| Available [Image Set](Image-Set) Properties
| -------------------------------------------
| wide_url
| widestar_url
| fwide_url

TODO: Probably more

### Collection
A [Collection](Collection) object.

### Series
A [Series](Series) object.

| Available [Series](Series) Properties
| -------------------------------------
| class
| description
| landscape_image
| media_type
| name
| portrait_image
| series_id
| url
