The Rpc Api is what crunchyroll.com uses for its ajax calls.

You call it at `www.crunchyroll.com/ajax/?req={request}` or `www.crunchyroll.com/xml/?req={request}`

Example: `http://www.crunchyroll.com/ajax/?req=RpcApiMedia_GetRecommendedMedia&media_id=623251`

## Requests
- [RpcApiUserQueue_Add](RpcApiUserQueue_Add)
- [RpcApiUserQueue_Delete](RpcApiUserQueue_Delete)
- [RpcApiUserQueue_Sort](RpcApiUserQueue_Sort)
- [RpcApiVideo_VideoView](RpcApiVideo_VideoView)
