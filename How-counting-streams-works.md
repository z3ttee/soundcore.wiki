# How does Soundcore capture the amount of times a song was streamed?
You may have asked yourself how the application actually collects the amount of streams for a song. This short description gives you a quick overview on how the system works. So let's dive in.

## What happens on "play"?
When you click the play button of an album, playlist, on an artist's page or wherever you find a play button, a few things happen in the background. First, the app reaches out to the backend application (REST Api) via an url. This normally triggers the whole streaming process. On that url we can find a special parameter called "token". This token is used to identify the listener as well as the song. But this token comes with some additional data consisting of an expiry and an inner token. The expiry is used to determine wether to try to save a record on the current stream or not. So a stream token expires after 30s but it does not expire the complete stream url. Even after these 30s you can still stream the song, but the system will not track that stream on your user account. \
This is done to prevent users from abusing the system and "botting" the amount of streams. You may now wonder, isn't it possible to just "bot" the stream amount during the 30s time window? No, because as mentioned above, there is another token inside the token which is unique for the whole process. So the stream is always unique and can only be tracked during the first request that happens in the 30s time window.

## What is the purpose of such a complex system?
It is by far not an optimal solution, but it adds a layer of security by preventing users from botting the amount of streams of a song

## Will the records on a stream persist forever?
No, because these records are only used for statistics like how often did a user listen to a certain artist etc during the last 30 days, those records are deleted after 30 days.