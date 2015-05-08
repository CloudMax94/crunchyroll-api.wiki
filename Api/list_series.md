# list_series
fetches information about series.

## Input (GET)

### media_type
- anime
- drama

### filter
- alpha
- featured
- newest
- popular
- prefix:
- simulcast
- tag:
- updated

### limit
The limit.

### offset
The offset.

## Response
An array of series objects containing the following properties:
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
