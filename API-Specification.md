The API Endpoints will be classified into 3 parts
* Viewing and Listing Entities (read only with some filtering) - GET Calls
* Adding/Editing an entity - POST calls
* Adding relationships between entities - POST calls

---

* We will use API conventions similar to Twitter and World Bank
* All view calls will be GET requests ans all add/edit/delete calls will be POST requests
* All responses will be in JSON (other formats may be supported later)

---
## Viewing and listing entities
### Schools
1. View list of Schools  
URL : GET /api/v:version/schools/list. Returns school name and IDs.  
**FIXME**: Find a good default per page  
**FIXME**: Also need a good list of filters  

2. View extended info on schools  
URL : /GET /api/v:version/schools/info  
**FIXME**: Find a good default per page  

3. View extended info on a particular school  
URL: GET /api/v:version/schools/school/:id  

### Assessments
1. View list of Assessments  
URL : GET /api/v:version/assessments/list. Returns assessment name, Assessment ID and start and end dates.  
**FIXME**: Find a good default per page  
**FIXME**: Also need a good list of filters  

2. View info on a particular Assessment  
URL : /api/v:version/assessments/assessment/:id  

