### DATABASE: DOCUMENT_MANAGER
**TABLE: USERS**<br>
-user_id<br>
-user_username<br>
-user_password<br>
-user_fname<br>
-user_lname<br>
-dep_id<br>

**TABLE: DEP**<br>
-dep_id<br>
-dep_name<br>

**TABLE: DOCS**<br>
-doc_id<br>
-doc_title<br>
-doc_desc<br>
-doc_date<br>
-doc_tag<br>
-user_id<br>

**TABLE: REVISION**<br>
-revision_id<br>
-doc_id<br>
-revision_date<br>
-file_revision<br>

**TABLE: MFILE**<br>
-mfile_id<br>
-revision_id<br>
-mfile_raw_filename<br>

**TABLE: SHARES**<br>
-doc_id<br>
-shares_id<br>

### ER Diagram

![](https://github.com/up1/soa_group6/blob/master/docs/pictures/database/database.PNG)


