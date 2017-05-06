fetches information about series based on a search query.

Protocol | Method
-------- | ------
HTTP     | GET

## Arguments
### q
The search query

### media_types
- anime
- drama
- anime|drama

### limit (Optional)
The limit.

### offset (Optional)
The offset.

### filter (Optional)
Filter which series properties to include.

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
