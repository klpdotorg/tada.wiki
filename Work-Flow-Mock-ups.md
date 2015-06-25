Keeping all the workflow mock-up images on this page. No drastic changes from the existing EMS have been proposed here. The Thoughtworks design suggestions have been factored into this design. Colour palette is the same as the KLP Website [$brand-orange, $pink-salmon, $green-leaf and $brand-blue]. Some entities may have fewer or more fields, I haven't looked at the DB, but the forms will align with attributes in the DB eventually.

Likely UI stack - Twitter bootstrap, Jquery
Interesting table design here - [HTML Table](http://mindmup.github.io/editable-table/)
Not sure how validations world work with this, but looks like a great option.

Not every workflow has been detailed. But a basic set that entails a discussion are below. 

# Workflow: Welcome Screen
## Role: DEO
![Welcome Screen](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_Login.jpg)

# Workflow: Modify Class
## Role: DEO
![Modify Class](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_ModifyClass.jpg)

## Workflow: Modify Primary School
In the two mock ups below, the panels are orange / green to distinguish the heirarchy. Not sure how feasable this is. But it brings a clear distinction in the hierarchies with the help of colour.
## Role: DEO
![Modify School](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_ModifySchool.jpg)

## Role: DEO
![Modify Preschool](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_ModifyPreschool.jpg)

# Workflow: Modify Cluster
In the two mock ups below the roles of the admin and DEO have been distinguished by the introduction of the admin tool bar. Also the DEOs don't have permissions to modify boundaries and necessary alerts are indicated.

## Role: DEO
![Modify Cluster](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_ModifyCluster.jpg)

## Role: Admin
![Modify Cluster -admin](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_ModifyCluster.jpg)

# Workflow: Modify Block
Again the DEOs don't have permissions to modify boundaries and necessary alerts are indicated.

## Role: DEO
![Modify Block](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_ModifyBlock.jpg)

## Role: Admin
![Modify Block -admin](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_ModifyBlock.jpg)

# Workflow: Add students
## Role: DEO
![Add Students](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_AddStudents.jpg)

# Workflow: Map Students to a Centre
## Role: DEO
![Map students](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_MapStudentsToCentre.jpg)

# Workflow: Manage Programs
## Role: Admin

This screen is an admin screen and uses a modal each for adding program and adding assessment, that have been indicated below. On completion of entry in the modal, the drop down for Programs and the table of assessments should get refreshed.

![Manage Programs](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_ManagePrograms.jpg)
![Add Program](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_AddProgram.jpg)
![Add Assessment](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/Admin_AddAssessment.jpg)

# Workflow: Assessment Entry
## Role: DEO

This screen is the assessment entry screen and closely follows the thoughtworks guideline for the same. The boundary navigation being collapsible will be most applicable here. Details of students on hover over the ID/Name and the validation alerts have been indicated. Occasionally students are added through this screen and single Add student modal has been mocked up over this screen. On adding the student, the student name should get added to the list ordered by name as would be on the data collection sheet

![Assessment Entry](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_AssessmentEntry.jpg)
![Add Student](https://github.com/klpdotorg/tada_ui/blob/master/workflow_mockups/DEO_AssessmentAddStudent.jpg)


