fetches information about series based on a search query.

Protocol | Method
-------- | ------
HTTP     | GET

## Arguments

### media_types
- anime
- drama
- anime|drama

### q
The search query

### filter (Optional)
Filter which series properties to include.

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
