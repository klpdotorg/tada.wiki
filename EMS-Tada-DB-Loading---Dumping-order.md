## Order of Loading/Dumping tables for EMS
### => indicates depends upon or foreign key relationship

  1. schools_academic_year
  2. schools_boundary_category
  3. schools_boundary_type
  4. schools_institution_management
  5. schools_institution_address
  6. schools_institution_category
  7. schools_institution_management
  8. schools_moi_type
  9. schools_staff_type
  10. schools_staff_qualifications
  11. schools_boundary => schools_boundary, schools_boundary_category, schools_boundary_type
  12. schools_programme => schools_boundary_type
  13. schools_assessment => schools_programme
  14. schools_question => schools_assessment
  15. schools_answer => schools_question # broken in production
  16. schools_institution => schools_boundary, schools_institution_category, schools_institution_address 
  17. schools_child => schools_moi_type
  18. schools_relations => schools_child
  19. schools_student => schools_child
  20. schools_institution_languages => schools_institution, schools_moi_type
  21. schools_studentgroup => schools_institution
  22. schools_assessment_class_association => schools_assessment
  23. schools_assessment_institution_association => schools_assessment, schools_institution
  24. schools_assessment_studentgroup_association => schools_assessment, schools_studentgroup
  25. schools_staff => schools_institution, schools_moi_type, schools_staff_type
  26. schools_staff_qualification => schools_staff_qualifications, schools_staff
  27. schools_staff_studentgrouprelation => schools_academic_year, schools_staff
  28. schools_student_studentgrouprelation => schools_academic_year, schools_studentgroup, schools_student

## Order of Loading/Dumping tables for tada
### => indicates depends upon or foreign key relationship

  1. schools_academicyear
  2. schools_boundarycategory
  3. schools_boundarytype
  4. schools_institutionmanagement
  5. schools_institutioncategory
  7. schools_moitype
  8. schools_stafftype
  9. schools_qualificationslist
  10. schools_boundary => schools_boundary, schools_boundarycategory, schools_boundarytype
  11. schools_programmeinstitution => schools_boundarytype
  12. schools_programmestudent => schools_boundarytype
  13. schools_assessmentinstitution => schools_programmeinstitution
  14. schools_assessmentstudent => schools_programmestudent
  15. schools_questioninstitution => schools_assessmentinstitution
  16. schools_questionstudent => schools_assessmentstudent
  17. schools_answerinstitution => schools_questioninstitution
  18. schools_answerstudent => schools_questionstudent 
  19. schools_institution => schools_boundary, schools_institutioncategory, schools_institutionmanagement
  20. schools_student => schools_moitype 
  21. schools_relations => schools_student
  22. schools_institution_languages => schools_institution, schools_moitype
  23. schools_studentgroup => schools_institution
  24. schools_assessmentinstitutionassociation => schools_assessmentstudent, schools_institution
  25. schools_assessmentstudentgroupassociation => schools_assessmentstudent, schools_studentgroup
  26. schools_staff => schools_institution, schools_moitype, schools_stafftype
  27. schools_staffqualification => schools_qualificationslist, schools_staff
  28. schools_staffstudentgrouprelation => schools_academicyear, schools_staff
  29. schools_studentstudentgrouprelation => schools_academicyear, schools_studentgroup, schools_student

## Copy commands

\copy schools_academicyear(id,name,active,start_year,end_year) FROM 'tada_tbl_dump/schools_academicyear.csv' DELIMITER ',' CSV HEADER;

\copy schools_boundarycategory(id,boundary_category) FROM 'tada_tbl_dump/schools_boundarycategory.csv' DELIMITER ',' CSV HEADER;

\copy schools_boundarytype(id,boundary_type) FROM 'tada_tbl_dump/schools_boundarytype.csv' DELIMITER ',' CSV HEADER;

\copy schools_institutionmanagement(id,name) FROM 'tada_tbl_dump/schools_institutionmanagement.csv' DELIMITER ',' CSV HEADER;

\copy schools_institutioncategory(id,name,category_type) FROM 'tada_tbl_dump/schools_institutioncategory.csv' DELIMITER ',' CSV HEADER;

\copy schools_institutionmanagement(id,name) FROM 'tada_tbl_dump/schools_institutionmanagement.csv' DELIMITER ',' CSV HEADER;

\copy schools_moitype(id,name) FROM 'tada_tbl_dump/schools_moitype.csv' DELIMITER ',' CSV HEADER;

\copy schools_stafftype(id,staff_type,category_type) FROM 'tada_tbl_dump/schools_stafftype.csv' DELIMITER ',' CSV HEADER;

\copy schools_qualificationlist(id,qualification) FROM 'tada_tbl_dump/schools_qualificationlist.csv' DELIMITER ',' CSV HEADER;

\copy schools_boundary(id,parent_id,name,boundary_category_id,boundary_type_id,active) FROM 'tada_tbl_dump/schools_boundary.csv' DELIMITER ';' CSV HEADER;

\copy schools_programmeinstitution(id,name,description,start_date,end_date,active,programme_institution_category_id) FROM 'tada_tbl_dump/schools_programmeinstitution.csv' DELIMITER ';' CSV HEADER;

\copy schools_programmestudent(id,name,description,start_date,end_date,active,programme_institution_category_id) FROM 'tada_tbl_dump/schools_programmestudent.csv' DELIMITER ';' CSV HEADER;

\copy schools_assessmentinstitution(id,programme_id,name,start_date,end_date,query,active,double_entry,flexi_assessment,primary_field_name,"PRIMARY_FIELD_TYPE") FROM 'tada_tbl_dump/schools_assessmentinstitution.csv' DELIMITER ',' CSV HEADER;

\copy schools_assessmentstudent(id,programme_id,name,start_date,end_date,query,active,double_entry,flexi_assessment,primary_field_name,"PRIMARY_FIELD_TYPE") FROM 'tada_tbl_dump/schools_assessmentstudent.csv' DELIMITER ',' CSV HEADER;

\copy schools_questioninstitution(id,name,question_type,score_min,score_max,grade,"order",double_entry,active,assessment_id) FROM 'tada_tbl_dump/schools_questioninstitution.csv' DELIMITER ',' CSV HEADER;

\copy schools_questionstudent(id,name,question_type,score_min,score_max,grade,"order",double_entry,active,assessment_id) FROM 'tada_tbl_dump/schools_questionstudent.csv' DELIMITER ',' CSV HEADER;

\copy schools_answerinstitution(id,question_id,answer_score,answer_grade,double_entry,status,creation_date,last_modified_date,flexi_data,last_modified_by_id,user1_id,user2_id) FROM 'tada_tbl_dump/schools_answerinstitution.csv' DELIMITER ',' CSV HEADER;

\copy schools_answerstudent(id,question_id,answer_score,answer_grade,double_entry,status,creation_date,last_modified_date,flexi_data,last_modified_by_id,user1_id,user2_id) FROM 'tada_tbl_dump/schools_answerstudent.csv' DELIMITER ',' CSV HEADER;

\copy schools_institution(id,dise_code,name,institution_gender,active,boundary_id,cat_id,mgmt_id,address,area,instidentification,instidentification2,landmark,pincode,route_information) FROM 'tada_tbl_dump/schools_institution.csv' DELIMITER ',' CSV HEADER;

\copy schools_student(id,active,dob,first_name,gender,last_name,middle_name,mt_id,uid) FROM 'tada_tbl_dump/schools_student.csv' DELIMITER ',' CSV HEADER;

\copy schools_relations(id,relation_type,first_name,middle_name,last_name,student_id) FROM 'tada_tbl_dump/schools_relations.csv' DELIMITER ',' CSV HEADER;
