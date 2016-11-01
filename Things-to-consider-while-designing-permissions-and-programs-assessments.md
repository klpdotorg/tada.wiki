Some notes I made after talking to Megha about permissions/programs etc..

- DEO permissions are of two types -- boundary and assessments. A DEO can have access to a boundary but not necessary all the assessments under the boundary. That's optional and the UI supports choosing the assessments under a boundary that a DEO needs access to. Also, each DEO can have access to only a specific boundary. Having permissions to a boundary does not imply that the DEO can enter assessments under that boundary. Boundary permissions and Boundary-Assessment permissions have been maintained separately in the DB.
**TODO: Haris - we need a way to query all the assessments under a boundary (whether it be district/block/cluster). We need a REST endpoint that does this efficiently. If this requires a change in DB, this is the time to get it worked out with Shivangi**

- Permissions - Following on from the point above, when a user logs into the frontend, we need
* Role of the user (DEO, DEE or Admin)
* What he has access to -- boundary ids and assessment ids. Boundary ids are a must for every user. Assessment id fields can be optional
**TODO: Shivangi, are we importing permissions from EMS? We are re-designing some of this. Are we going to be able to port what we already have and map it to the new DB?**

- Answers to assessments : Megha pointed out that one of the biggest things we'll have to do in the UI is verify answers. We are going to need a custom REST call that will tell us if this answer is a double-entry and if so, has an answer already been entered for it. Maybe a single call can return the answer also so front-end can verify the answer.

- For the frontend -- once a program is deactivated, no edits are possible to it

Solved:

- **Need a REST endpoint that'll return programs for primary or preschool. Right now, there's only a single endpoint and I didn't see anything that tells me if its primary or preschool. Haris?**

Fix: Each programme record returned by the programmes/ endpoint will have the following field now: `programme_institution_category":{"id":2,"boundary_type":"PreSchool"}`