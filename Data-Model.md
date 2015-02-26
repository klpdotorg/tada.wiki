This page will document the current data model / DB structure and note the changes which we will eventualy do for the new app. The transformations are listed table by table

### Full History Table
  - Table Name - fullhistory_fullhistory
  - Number of rows - 3.08M (as on 26th Feb 2015)
  - Notes - This table needs to be deleted. Currently it is not very useful and takes up a lot of space and slows down the application. It will be replaced either by [reversion django plugin](https://github.com/etianen/django-reversion) or a simple file based audit log. Using reversion will give us ability to revert back changes made in the last x days. With audit log they will have to be done manually. The other problem with this table is that it is very hard to index as it is not structured properly and uses JSON to store old and new values which is suboptimal.

### Full History Request table
  - Table Name - fullhistory_request
  - Number of rows - 78K (as on 26th Feb 2015)
  - Notes - This table needs to be deleted. This is an access log table which notes the page the user accessed and the url stub of the page. This can be replaced by an access log. There is no reason for this to be in the database. Also I am not sure if this is used at all.

### Object Permissions (multiple tables)
  - Table Names - object_permissions_group_* ,object_permissions_institution_* 
  - Number of rows - variable
  - Notes - All these tables will be removed and user permissions needs to be recreated using [Django-guardian](https://github.com/lukaszb/django-guardian). Django-guradian uses object permissions internally but simplfies the user management and permissions model. More info about permissions [here](https://github.com/klpdotorg/tada/wiki/User-Permissions-Model)

### Schools Academic Year
  - Table Names - schools_academic_year

### Schools Answers 
  - Table Names - schools_answer

### Schools Assessments
  - Table Names - schools_assessment

### School Assesment Class Association
  - Table Names - schools_assessment_class_association

