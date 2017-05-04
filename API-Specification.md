## Users
The add/create user functionality is still the `/register/` endpoint. To list all the users and modify any of them, you have `/auth/users/` endpoint now.

So the PATCH would look something like:

```
curl -H "Content-Type:application/json" -H "Authorization: Token ee71aefc7dd21a3e6e88e0142b1da6a0db298cf8" -X PATCH -d '{"password":"nyo"}' "http://localhost:8000/auth/users/4/"
```

or:

```
curl -H "Content-Type:application/json" -H "Authorization: Token ee71aefc7dd21a3e6e88e0142b1da6a0db298cf8" -X PATCH -d '{"first_name":"kyo", "last_name":"kusanagi"}' "http://localhost:8000/auth/users/4/"


{"email":"huru@what.com","id":4,"username":"whatnot","groups":[],"first_name":"kyo","last_name":"kusanagi"}
```

You cannot edit the `id` and the `username` fields. However, if you try, no errors will be thrown. That is by design apparently of the DRF library. Refer https://github.com/tomchristie/django-rest-framework/issues/1655#issuecomment-47097476.

## Programmes

```
curl -H "Content-Type:application/json" -H "Authorization: Token ee71aefc7dd21a3e6e88e0142b1da6a0db298cf8" -X POST -d '{"active":"0","description":"Delete","name":"Delete","programme_institution_category":"1"}' "http://localhost:8000/api/v1/programmes/" | python -m json.tool

{
    "active": 0,
    "description": "Delete",
    "end_date": "2017-05-30",
    "id": 68,
    "name": "Delete",
    "programme_institution_category": 1,
    "start_date": "2016-12-20"
}
```

The field is actually a FK to BoundaryType. Like so:
```
programme_institution_category = models.ForeignKey(BoundaryType,blank=True, null=True)
```

So you would have to pass in `programme_institution_category:1` if that is a Primary School and pass in `programme_institution_category:2` if it is a PreSchool.

## Assessments

`/programmes/id/assessments/id/`

```
curl -H "Authorization: Token ee71aefc7dd21a3e6e88e0142b1da6a0db298cf8" -X GET 'http://localhost:8000/api/v1/programmes/52/assessments/'

{
    "count": 2,
    "next": null,
    "previous": null,
    "results": [
        {
            "active": 2,
            "double_entry": true,
            "end_date": "2015-12-30",
            "id": 229,
            "name": "Anganwadi Indicator",
            "programme": 52,
            "query": "",
            "start_date": "2014-08-18",
            "type": 1
        },
        {
            "active": 2,
            "double_entry": true,
            "end_date": "2015-12-30",
            "id": 293,
            "name": "Anganwadi Indicator Bangalore",
            "programme": 52,
            "query": "",
            "start_date": "2014-08-18",
            "type": 1
        }
    ]
}
```

The `type` has the following Integer value mapping:
```
ASSESSMENT_TYPE = [(1, 'Institution'), (2, 'Student Group'), (3, 'Student')]

```

## Assessment StudentGroup Mapping
'/assessmentstudentgroupmap/'

-To create the mapping pass one or more comma separated boundary ids or institution ids, along with one or more assessment ids and student groups in a POST request
e.g.
```
/assessmentstudentgroupmap/?assessmentid=65,66&boundaryid=586&studentgroup=7
```

### Assessment Institution Mapping
'/assessmentinstitutionmap/'

-To create the mapping pass one or more comma separated boundary ids or institution ids, along with one or more assessment ids in a POST request
e.g.
```
/assessmentinstitutionmap/?assessmentid=65,66&institutionid=1804
```


## Students

`/students/`

- There are two ways to access the students that belong to a studentgroup:

`/institutions/id/studentgroups/id/students/`

`/studentgroups/id/students/` (Could be deprecated if you're good with the one above)

## StudentGroups

`/institutions/id/studentgroups/`

- To get all the StudentGroups that a Student belongs to, you can do:

`/students/id/studentgroups/`

## StudentGroups <-> Student mapping

- There are two ways to map Students and StudentGroups

`/students/id/studentgroups/id/enrollment/`

`/studentgroups/id/students/id/enrollment/` (Can be deprecated if you don't require the `/studentgroups/id/students/`)

Whichever endpoint you use, the following json has to be passed in:
```json
{"active":"1","academic":102,"student":2294002,"student_group":3480962}
```

Both the `student` and `student_group` values are required in the json explicitly. The ids mentioned in the URL are not considered.

```
curl -H "Content-Type:application/json" -H "Authorization: Token ee71aefc7dd21a3e6e88e0142b1da6a0db298cf8" -X POST -d '{"active":"1","academic":102,"student":2294002,"student_group":3480962}' "http://localhost:8000/api/v1/students/2294002/studentgroups/3525154/enrollment/" | python -m json.tool
{
    "academic": 102,
    "active": 1,
    "id": 2,
    "student": 2294002,
    "student_group": 3480962
}
```


--------------------------------------------------

# Initial definitions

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
1. View consolidated list of Assessments (similar to doing a call to both the APIs below)  
URL : GET /api/v:version/assessments/list. Returns assessment name, assessment type, assessment ID and start and end dates.  
**FIXME**: Find a good default per page  
**FIXME**: Also need a good list of filters  

2. View list of Institution Assessments  
URL : GET /api/v:version/assessments/institution/list. Returns assessment name, assessment type, assessment ID and start and end dates.  
**FIXME**: Find a good default per page  
**FIXME**: Also need a good list of filters

3. View list of Student Assessments  
URL : GET /api/v:version/assessments/student/list. Returns assessment name, assessment type, assessment ID and start and end dates.  
**FIXME**: Find a good default per page  
**FIXME**: Also need a good list of filters

4. View info on a particular Assessment  
URL : /api/v:version/assessments/assessment/:id  

### Boundaries  
All of these return boundary id and boundary name
   
1. View list of schools boundary by district  
URL : /api/v:version/boundary/schools/district/list  

2. View list of schools boundary by district id -> blocks  
URL : /api/v:version/boundary/schools/:district_id/block/list  

3. View list of schools boundary by district id -> block id -> cluster id  
URL : /api/v:version/boundary/schools/:district_id/:block_id/cluster/list  

4. View list of preschools boundary by district  
URL : /api/v:version/boundary/preschools/district/list  

5. View list of preschools boundary by district id -> project  
URL : /api/v:version/boundary/schools/:district_id/project/list  

3. View list of schools boundary by district id -> project id -> circle id  
URL : /api/v:version/boundary/schools/:district_id/:project_id/circle/list

## Programme
1. View consolidated list of Programmes (similar to doing a call to both the APIs below)  
URL : GET /api/v:version/programme/list. Returns programme name, programme type, programme ID and start and end dates.  
**FIXME**: Find a good default per page  
**FIXME**: Also need a good list of filters  

2. View list of Institution programmes  
URL : GET /api/v:version/programmes/institution/list. Returns programme name, programme type, programme ID and start and end dates.  
**FIXME**: Find a good default per page  
**FIXME**: Also need a good list of filters

3. View list of Student programmes  
URL : GET /api/v:version/programmes/student/list. Returns programme name, programme type, programme ID and start and end dates.  
**FIXME**: Find a good default per page  
**FIXME**: Also need a good list of filters

4. View info on a particular programme  
URL : /api/v:version/programmes/programme/:id  