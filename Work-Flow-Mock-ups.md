Keeping all the workflow mock-up images on this page. No drastic changes from the existing EMS have been proposed here. The Thoughtworks design suggestions have been factored into this design. Colour palette is the same as the KLP Website [$brand-orange, $pink-salmon, $green-leaf and $brand-blue]. Some entities may have fewer or more fields, I haven't looked at the DB, but the forms will align with attributes in the DB eventually.

Likely UI stack - Twitter bootstrap, Jquery
Interesting table design here - [HTML Table](http://mindmup.github.io/editable-table/)
Not sure how validations world work with this, but looks like a great option.

Not every workflow has been detailed. But a basic set that entails a discussion are below. 

# Workflow: Welcome Screen
## Role: DEO
![Welcome Screen](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_Login.jpg)

## Workflow: Add Primary School
All add operations will be on click of right top orange buttons, that will then populate the work area with an add form. On successful addition, the tree will refresh with the new object and can be clicked on to Modify/Delete
## Role: DEO
![Modify School](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_AddSchool.jpg)

# Workflow: Modify Block
Again the DEOs don't have permissions to modify boundaries and necessary alerts are indicated.

## Role: DEO
![Modify Block](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_ModifyBlock.jpg)

## Role: Admin
![Modify Block -admin](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_ModifyBlock.jpg)
# Workflow: Modify Cluster
In the two mock ups below the roles of the admin and DEO have been distinguished by the introduction of the admin tool bar. Also the DEOs don't have permissions to modify boundaries and necessary alerts are indicated.

## Role: DEO
![Modify Cluster](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_ModifyCluster.jpg)

## Role: Admin
![Modify Cluster -admin](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_ModifyCluster.jpg)

## Workflow: Modify Primary School
In the two mock ups below, the panels are orange / green to distinguish the heirarchy. Not sure how feasable this is. But it brings a clear distinction in the hierarchies with the help of colour.
## Role: DEO
![Modify School](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_ModifySchool.jpg)

## Role: DEO
![Modify Preschool](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_ModifyPreschool.jpg)

# Workflow: View Class
## Role: DEO
![View Class](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_ViewClass.jpg)

# Workflow: Modify Class
## Role: DEO
![Modify Class](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_ModifyClass.jpg)

# Workflow: Add students
## Role: DEO
![Add Students](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_AddStudents.jpg)

# Workflow: List Students/ Map Students to a Centre
## Role: DEO
![Map students](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_MapStudentsToCentre.jpg)

# Workflow: Edit Student
## Role: DEO
![Edit student](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_ModifyStudent.jpg)

# Workflow: Manage Programs
## Role: Admin

This screen is an admin screen and uses a modal each for adding program and adding assessment, that have been indicated below. On completion of entry in the modal, the drop down for Programs and the table of assessments should get refreshed. 

Note the option of "COPY ASSESSMENT" -It duplicates the assessment along with the questions. Very useful - in copying pretest to posttest - which are usually identical.

![Manage Programs](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_ManagePrograms.jpg)
![Add Program](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_AddProgram.jpg)
![Add Assessment](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_AddAssessment.jpg)
![Edit Assessment](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_EditAssessment.jpg)

# Workflow: Manage Questions
## Role: Admin

You can get to this screen by clicking on the Questions button for any selected program and against a corresponding assessment.

![Manage Questions](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_ManageQuestions.jpg)
![Add Question](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_AddQuestion.jpg)

# Workflow: Assessment Entry
## Role: DEO

This screen is the assessment entry screen and closely follows the thoughtworks guideline for the same. The boundary navigation being collapsible will be most applicable here. Details of students on hover over the ID/Name and the validation alerts have been indicated. Occasionally students are added through this screen and single Add student modal has been mocked up over this screen. On adding the student, the student name should get added to the list ordered by name as would be on the data collection sheet

![Assessment Entry - Student Type](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_AssessmentEntry.jpg)
![Add Student](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_AssessmentAddStudent.jpg)
![Assessment Entry - Class Type](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_AssessmentEntryClass.jpg)
![Assessment Entry - School Type](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_AssessmentEntrySchool.jpg)

# Worflow: Admin Toolbar - Add Root Boundary
## Role: Admin
![Add Root Boundary](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_AddDistrict.jpg)

# Worflow: Admin Toolbar - Assign Permissions
## Role: Admin
![Assign Permissions](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_AssignPermissions.jpg)

# Worflow: Admin Toolbar - Add Users
## Role: Admin
This starts with a list and on adding the User, the list gets refreshed. Not sure if Edit should be a separate modal or we allow edits inside the table. Can decide based on implementation. This is the case with all tables have objects for edit.
![List Users](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_ListUsers.jpg)
![Create User](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_CreateUser.jpg)
![Edit User](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_EditUser.jpg)

# Worflow: Admin Toolbar - Map Assessments
## Role: Admin
This is currently being done from the backend. Wondering if it can be done from the Admin interface. If we have class and assessment type info against the assessment, this command should be able to determine the class id to use for mapping, from the school id provided. This is an improvement over the current workflow and saves the admin from running a query for class ids.
![Map Student Assessments](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_MapAssessmentsStudent.jpg)
![Cluster selected](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_MapAssessmentsClusterSelect.jpg)
![Map Class Assessments](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_MapAssessmentsClass.jpg)
![Map School Assessments](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_MapAssessments.jpg)

# Worflow: Admin Toolbar -Activate/Deactivate Entities
## Role: Admin
This is a functionality of the current ems that allows the admin the resurrect "deleted" objects - Since that are only soft deleted. Rarely used, but the intention was to audit/log any such activity on the database.
![Activate Entity](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_ActivateEntity.jpg)

# Worflow: Admin Toolbar - Dashboard
## Role: Admin
This is a brand new feature. I think the data is all there. But I'm not sure from a performance point of view how much of this is feasible. Also it allows for generating and downloading the DEO report on the fly. I'm not sure that is possible either. Instant download or Trigger for e-mail are the two ways to generate reports of this screen. We can discuss at implementation phase, which is likely to work. 
![Admin Dashboard](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_Dashboard.jpg)
