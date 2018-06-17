Sequence Diagram   
A sequence diagram shows object interactions arranged in time sequence. It depicts the objects and classes involved in the scenario and the sequence of messages exchanged between the objects needed to carry out the functionality of the scenario. Sequence diagrams are typically associated with use case realizations in the Logical View of the system under development. Sequence diagrams are sometimes called event diagrams or event scenarios.

**User (Any User) - interacts with - Playlist(Domain Object)  
& System(MusicHub App) - interacts with- API (Napster+Spotify)  
& Domain objects (Playlist) to domain objects (Tracks)**

The following sequence diagram depicts the interactions between the user (Anonymous, Admin, Listener, Artist, Advertiser, Writer) of our web application to our domain object - Playlists

- A Playlist contains set of Tracks (songs).
- A user can search for a playlist by title/artist/album/genre. Once the results are fetched, he/she can view the complete description of a particular Playlist.
- A user can also play the Playlist which plays all the tracks one after the other.
- A user can like/follow the Playlist.

![Playlist sequence diagram](https://github.com/sreekmatta/cs5200_summer2018_the_vikings/blob/master/uml%20diagrams/playlist-domain-object-sequence-diagram.png)