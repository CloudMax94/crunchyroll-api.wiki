The Rpc Api is what crunchyroll.com uses for its ajax calls.
You call it at www.crunchyroll.com/ajax/
You specify request in the 'req' argument.
Example: `http://www.crunchyroll.com/ajax/?req=RpcApiMedia_GetRecommendedMedia&media_id=623251`

## Requests
- [UserQueue_Add](RpcApiUserQueue_Add)
- [UserQueue_Delete](RpcApiUserQueue_Delete)
- [UserQueue_Sort](RpcApiUserQueue_Sort)
- [Video_VideoView](RpcApiVideo_VideoView)
