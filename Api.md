The following API is what crunchyroll uses for its applications. A session id must always be specified.

Response Type | URL
------------- | ------------------------------------------------------------------
JSON          | api.crunchyroll.com/{request}.{version}.json?&session_id={sess_id}
XML           | api.crunchyroll.com/{request}.{version}.xml?&session_id={sess_id}

## Requests
- [add_to_queue](add_to_queue)
- [batch](batch)
- [categories](categories)
- [info](info)
- [list_locales](list_locales)
- [list_media](list_media)
- [list_series](list_series)
- [log](log)
- [login](login)
- [logout](logout)
- [queue](queue)
- [recently_watched](recently_watched)
- [remove_from_queue](remove_from_queue)
- [start_session](start_session)
