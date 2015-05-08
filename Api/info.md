# info
fetches information about a media, collection or series.

## Input (GET)
You may only specify one of the following inputs.

### media_id

### collection_id

### series_id

## Response
TODO: add response information for media

### Media

### Collection
A collection object containing the following properties:
- availability_notes
- class
- collection_id
- complete
- created
- description
- landscape_image
- media_type
- name
- portrait_image
- season
- series_id

landscape_image and portrait_image have the following properties:
- full_url
- fwide_url
- fwidestar_url
- height
- large_url
- medium_url
- small_url
- thumb_url
- wide_url
- widestar_url
- width

### Series
A series object containing the following properties:
- class
- description
- landscape_image
- media_type
- name
- portrait_image
- series_id
- url

landscape_image and portrait_image have the following properties:
- full_url
- fwide_url
- fwidestar_url
- height
- large_url
- medium_url
- small_url
- thumb_url
- wide_url
- widestar_url
- width
