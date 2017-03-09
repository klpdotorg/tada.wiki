## Users (Individual Users)

## Entities (to which Permissions can be assigned)
  - If you have permission to a higher level of hierarchy then you can get permissions to the lower levels automatically as seen in the Hierarchies below
     - District -> Block -> Cluster -> Primary Schools
     - District -> Project -> Circle -> Preschools
  - If you have access to the schools then you have access to all the permissions to all the Students and Teachers of the Schools
     - Schools -> Teachers
     - Schools -> Students
     - Schools -> Assessments
     - Schools -> Class (StudentGroups)
  - Assessments have Questions and Answers
    - Assessments -> Questions (only Admin can have these)
    - Assessments -> Answers (Admin, DEE, DEO can be given permissions to add answers)

### Quick Cautionary Note    
A DEO / DEE/ Admin can edit an answer, only if they have permission both to the institution and the assessment that is mapped to the institution.

## Roles
  - Admin [All Perms everywhere, can create users, Can add questions to assessments]
  - DEE (Data Entry Executive) [Can assign permissions to those entities below his hierarchy]
  - DEO (Data Entry Operator) [Can only modify/add/delete objects to which he does have permissions]

## Permissions
  - Add
  - Delete
  - Edit
  - View
  - Assign Permissions

## Notes
The difference between a DEE and DEO is that a DEE can assign permissions to the hierarchy to those below his level. A DEO can never assign permissions. A DEO can only add/modify/delete an object to which he has permissions.