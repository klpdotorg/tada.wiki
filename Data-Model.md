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

### Schools Child
  - Table Name - schools_child
  - Rows - 1.5M
  - Notes - This is a partitioned table which need not be partitioned but needs to be indexed properly. It has personal data of all the schoolcholdren in schools with their name, dob, mother tongue etc. This table is never imported into KLP-WWW as this data needs to be anonymised.

### Schools Institution
  - Table Name - schools_institution
  - Rows - 24K
  - Notes - This table has the basic information about the school (Along with DISE code).

### Schools Institutions Address
  - Table Name - schools_institution_address
  - Rows - 116K
  - Notes - This table contains extended information about the schools such as address and landmarks

### Schools Institution category
  - Table Name - schools_institution_category
  - Rows - 7
  - Notes - This table is a foreign key table for categories of schools institutions

### Schools Institution Languages
  - Table Name - schools_institution_languages
  - Rows - 1.5K
  - Notes - Mapping between schools institutions and medium of instructions (moi_type). This table can be merged into schools_institution table unless there is a good reason not to do so. 

### Schools Intitution Management
  - Table Name - schools_institution_management
  - Rows - 24
  - Notes - Foreign key table with type of schools management category. Useful in finding aided Vs unaided schools, public or private or thos e targetted towards a particular community (SC, ST, Muslim-Madrasa, sainik, NRI)

### Schools Medium of Instructions
  - Table Name - schools_moi_type
  - Rows - 18
  - Notes - Foreign key tables with list of languages used as medium of instructions

### Schools Programme
  - Table Name - schools_programme
  - Rows - 62
  - Notes - List of programmes on which assessments are made with name, start-date and end-date

### Schools Questions
  - Table Name - schools_question
  - Rows - 6K
  - Notes - List of assessment questions with max/min scores or grades, order and double entry flag. This can only be modified by the superuser/admin.

### Schools Relations
  - Table Name - schools_relations
  - Rows - 2.1 M
  - Notes - This is a partitioned table which is not used often. This contains information about families of the kids including mothers/Fathers names. This table will never be imported into KLPWWW as this information needs to be anonymised.

### Schools Staff
  - Table Name - schools_staff
  - Rows - 16K
  - Notes - Details of school teachers. Needs o be anonymised and cannot be imported into KLPWWW.

### Schools Staff Qualification
  - Table Name - schools_staff_qualification
  - Rows - 9926
  - Notes - This is a mapping table which links teacher id to their professional qualifications. This can be merged into schools_staff table unless there is a good reason not to.

### Schools Staff Qualification
  - Table Name - schools_staff_qualifications
  - Rows - 21
  - Notes - Foreign Key table. List of possible staff qualifications.

### Schools Staff Type
  - Table Name - schools_staff_type
  - Rows - 4
  - Notes - Foreign key table indicating the position of the teacher in the school hierarchy.

### Schools Student
  - Table Name - schools_student
  - Rows - 1.3M
  - Notes - Partitoned table TBD. This table is used to map a child_id to a student_id which is associated with a institution/school. 

### Schools Student Group Relation
  - Table Name - schools_student_studentgrouprelation
  - Rows - 6.8M
  - Notes - This is a partitioned table that maps individual students to student groups (classes)

### Schools Studentgroups
  - Table Name - schools_studentgroup
  - Rows - 1.1M
  - Notes - Partitioned table that list student groups (classes) and maps them to schools.

### Schools Tagged Item
  - Table Name - schools_taggeditem
  - Rows - 0
  - Notes - Empty table probably can be removed safely after checking the code.

### Schools User Assessments Permissions
  - Table Name - schools_userassessmentpermissions
  - Rows - 
  - Notes - Highly partitioned table that might need to be removed after reworking the [user model permissions](https://github.com/klpdotorg/tada/wiki/User-Permissions-Model).