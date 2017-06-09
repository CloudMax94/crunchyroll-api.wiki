fetches information about media.

Protocol | Method
-------- | ------
HTTP     | GET

## Arguments
You may only specify one id argument

### collection_id
### series_id
### sort (Optional)
- asc
- desc
### limit (Optional)
The limit.

### offset (Optional)
The offset.

### locale (Optional)
Unknown

## Response
### Media
An array of [Media](Media) objects.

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