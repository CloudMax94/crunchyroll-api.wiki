fetches information about series.

Protocol | Method
-------- | ------
HTTP     | GET

## Arguments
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

### limit (Optional)
The limit.

### offset (Optional)
The offset.

## Response
An array of [Series](Series) objects.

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
