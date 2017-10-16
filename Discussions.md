# Discussions

This page is intended for project discussions, such as uncertainties, feature requests and other debates. Once they are approved or rejected they will put on issues or simply deleted.


## Questions:

*  Should Itinerary_Flights join table have a OneToMany or ManyToMany relationship? (see diagrams folder). 
***

 Could go both ways, not to implement it is easier and does not introduce any problems, will skip, at least for now.
* How and when should we do transactions (begin and commit)? After each insert? After more inserts? - Does JTA eliminate the need of taking care of transactions?
***

 JTA (Java Transaction API will handle commits and rollbacks for us), might still need some interventions in cases where more tables are altered at the same time? Not sure.

* Which is the correct maven scope for JDBC drivers?
***

Runtime sounds fine. It is needed by JPA and JTA via persistence.xml in order to access the DB, no compile time dependencies are needed, i.e., no import org.mariadb.*

* Should we use DAO?
***

Yes, repository pattern might be a alternative? Not sure.
