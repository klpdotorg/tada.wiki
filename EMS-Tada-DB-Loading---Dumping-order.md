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