**Sequence Diagram**
A sequence diagram shows object interactions arranged in time sequence. It depicts the objects and classes involved in the scenario and the sequence of messages exchanged between the objects needed to carry out the functionality of the scenario. Sequence diagrams are typically associated with use case realizations in the Logical View of the system under development. Sequence diagrams are sometimes called event diagrams or event scenarios.

**User (Any User) - interactions - Track (Domain Object) & **
**System(MusicHub App) - interactions - API (Napster+Spotify)**

***

The following sequence diagram depicts the interactions between the user (Anonymous, Admin, Listener, Artist, Advertiser, Writer) of our web application to our domain object - Tracks

- A Track represents a song. 
- A user can search for a song by title/artist/album/genre/playlist. Once the results are fetched, he/she can view the complete description of a particular track.
- A user can also play the track.
- A user can like/follow the track.

![Track - sequence diagram](https://github.com/sreekmatta/cs5200_summer2018_the_vikings/blob/master/uml%20diagrams/track-domain-object-sequence-diagram.png)