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
  - Table Name - schools_academic_year
  - Rows - 22 (as on 26th Feb 2015)
  - Notes - This table will not be touched and used as it is. This has id to academic mapping and is used in different table for associating data with academic year.

### Schools Answers 
  - Table Name - schools_answer
  - Rows - about 21M rows (as on 26th Feb 2015)
  - Notes - This table is one of the largest in the syetm and is used for storing answers for all the assessment. The indexes need to be reworked on these after completing the queries. This is not optimised for various query patterns. Inserts should be fast in this table as much of the data entry is into this table. This also has foreign keys into several other tables. Also fields to be noted include flexi_data and double_entry columns. This table is also partitioned and may need to be repartitioned for optimising input.

### Schools Assessments
  - Table Name - schools_assessment
  - Rows - 257
  - Notes - This table has all the assessment metadata. Notable fields are double entry and flexi fields. Need to find out more about primary_field_name and primary_field_type.

### School Assessment Class Association
  - Table Name - schools_assessment_class_association
  - Rows - 0 
  - Notes - Currently unused it seems. a possible candidate for removal from the db after going through the code.

### School Assessment Instituion Assessment
  - Tables Name - schools_assessment_institution_association
  - Rows - 5.2K
  - Notes - Mapping table between assessmnet and institution

### School Assessment Lookup
  - Table Name - schools_assessment_lookup
  - Rows - 0
  - Notes - Currently unused it seems. a possible candidate for removal from the db after going through the code.

### Schools assessment studentgroup association
  - Table name - schools_assessment_studentgroup_association
  - Rows - 168K
  - Notes - Mapping table for studentgroups (classes) to assessements

### Schools Boundary
  - Table Name - schools_boundary
  - Rows - 2864 
  - Notes - This is the master mapping table of boundaries of primary schools and preschools. It also has a flag which notes whethere it is active or inactive.

### Schools Boundary Category
  - Table Name - schools_boundary_category
  - Rows - 7
  - Notes - Foreign key table with ids for different hierarchies of primary/pre school boundaries

### Schools Boundary Type
  - Table Name - schools_boundary_type
  - Rows - 2
  - Notes - Foreign Key table with ids for pre/primary school hierarachies



