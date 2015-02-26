This page will document the current data model / DB structure and note the chanegs which we will eventualy do for the new app. The transformations are listed table by table

### Full History Table
  - Table Name - fullhistory_fullhistory
  - Number of rows - 3.08M (as on 26th Feb 2015)
  - Notes - This table needs to be deleted. Currently it is not very useful and takes up a lot of space and slows down the application. It will be replaced either by [reversion django plugin](https://github.com/etianen/django-reversion) or a simple file based audit log. Using reversion will give us ability to revert back changes made in the last x days. With audit log they will have to be done manually. The other problem with this table is that it is very hard to index as it is not structured properly and uses JSON to store old and new values which is suboptimal.