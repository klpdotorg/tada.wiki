# Workflows
## Select Primary Schools
 - Click on District -> Block -> Cluster -> School -> Class -> Students
   - For Schools
     - Edit a Schools
     - Delete Schools
     - Add a Class
     - Add Teacher
     - View Teacher
   - For Class
     - Edit a Class
     - Delete a Class
     - Add Students
     - Edit Students
     - Delete Students

## Select Preschools
 - Click on District -> Project -> Circle -> Preschool -> Class or Center (Age groups)
   - Add Center
   - Edit Anganwadi
   - Delete Anganwadi
   - Add Teacher
   - View Teacher
 - Notes - Center is based on agegroup (2-4, 4-6)
 - Select Class 
   - Map Student to a Center (Age Group)
   - Edit Student
   - Delete Student

## Programme
 - Select Primary Schools
   - Add Programme
     - Fields -> Start Date, End Date, Name, Description
     - Add Assessment
       - Fields -> Start Date, End Date, Name, Assessment Type [Student | Student Group | Institution], Double Entry Check, Flexi-Assessment
     - Edit Programme
     - Delete Programme
   - Go to Assessment
     - Edit Assessment
     - Delete Assessment
     - Copy (& Rename) Assessment
     - Add Questions to Assessment
         - Question
         - Type -> Marks [Max|Min] or Grade [Alpha]
         - Order

## Filter By Programme
  - Select Primary / Preschool
    - Select Programme
      - Select Hierarchy
        - Select School / Class
          - Students
            - Enter Answers
          - Add Student (automatically mapped to Class / Programme / Assessment Hierarchy)

## Add Root Boundary For School
  - District
    - Add Block
    - Edit District
    - Delete District
  - Block
    - Add Cluster
    - Edit Block
    - Delete Block
  - Cluster
    - Add Institution
    - Edit Cluster
    - Delete Cluster


## Add Root Boundary For Preschool
  - District
    - Add Project
    - Edit District
    - Delete District
  - Project
    - Add Circle
    - Edit Project
    - Delete Project
  - Circle
    - Add Institution
    - Edit Circle
    - Delete Circle

## In Institution (Addition of Foreign Keys)
  - Add Language 
  - Category of School
  - Management

## Create Users (Only Superuser can do this)
  - Username
  - Password
  - Role
    - Superuser (not seen in the UI)
    - AdminGroup
    - DEE (Data Entry Executive)
    - DEO (Data Entry Operator)

## Give Permissions
  - District
  - Block
  - Cluster 
  - Primary School
  - Project
  - Circle
  - PreSchool
  - Assessment

## List Users

## Notes
  - There is a is_deleted Flag flag for all entities