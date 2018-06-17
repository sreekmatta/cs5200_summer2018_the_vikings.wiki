**Sequence Diagram**
A sequence diagram shows object interactions arranged in time sequence. It depicts the objects and classes involved in the scenario and the sequence of messages exchanged between the objects needed to carry out the functionality of the scenario. Sequence diagrams are typically associated with use case realizations in the Logical View of the system under development. Sequence diagrams are sometimes called event diagrams or event scenarios.

**User (Any User) - interacts with - Album (Domain Object)   
& System(MusicHub App) - interacts with- API (Napster+Spotify)   
& Domain objects (Album) to domain objects (Tracks)**

The following sequence diagram depicts the interactions between the user (Anonymous, Admin, Listener, Artist, Advertiser, Writer) of our web application to our domain object - Albums

- An Album contains set of Tracks (songs). 
- A user can search for an Album by title/artist/genre. Once the results are fetched, he/she can view the complete description of a particular Album. 
- A user can also play the Album which plays all the tracks one after the other. 
- A user can like/follow the Album.
![Sequence diagram album](https://github.com/sreekmatta/cs5200_summer2018_the_vikings/blob/master/uml%20diagrams/album-domain-object-sequence-diagram.png)