## Basic User Relationships

I took a stab at defining some basic relationships between the user, the businesses, the locations, and the routes.

* A **user** could be a business owner, and business kitchen employee, a BPB crew member, or a BPB admin.  Permissions will vary for each of those.  A single user could be attached to one, or more than one business.

* A **business** could own more than one location.  For example, Linnaea's has a cafe and also an offsite kitchen.  We deliver to both but it is all billed to the same business.

* A **location** could belong to more than one route.  For example, if a location has pastries in their order, we will deliver before 7 am.  But if they only have lunch items, we may move them to a later lunch route.  We may also move a location to a later route if products won't be ready until then.

* A **route** could have only one, but most likely will have many locations.
![](https://github.com/danberkeland/BPBWholesaleSite/blob/main/WholesaleWireframe/resources/basicUserERD.png)