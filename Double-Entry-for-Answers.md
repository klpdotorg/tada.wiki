Currently the Double Entry is supported for answers. Double entry ensures that the answers entered are right and there are no errors during the data entry process.
  1. **Double entry flag**
     The API for adding answers has an extra flag that notes whether double entry has been enabled for the assessment or not. Also the Answers API will have a flag that tell whether this is a first attempt or the 2nd attempt. The algorithm for double entry checking is as follows:
     * In the 1st attempt (if double entry is enabled), the entry goes to the temp holding table. If not then it goes directly to the finalized table.
     * In the 2nd attempt, it is checked if the entries are the same. If yes then they are added to the finalized table.
     * In the 2nd attempt, if the entries are not matching then they are sent back to the UI in the form of an array and the UI will highlight those in red. The user will then modify or apply the same data and this will be added to the finalized database.

  2. **Temp holding table**
     The temp holding table (temp_answers) is identical to the answers table in schema. This is like the holding area for the answers so that only double checked answers or high confidence answers make it to the final table. There will be logging entries even for entries to the temp table.

  3. **Logging for compensation**
     For any addition or edition of an entity, we will have a logging entry. Each logging entry will have the following format / information:
     * DEO user name
     * Timestamp
     * Entity name
     * Operation (one of Addition or Edition)

  4. **Running it in a transaction**
     When the 2nd entry of the double entry is made, then the following operations should be run in a transaction so that it is atomic.
     * Remove entries from the temp_answers table.
     * Add entries into the answers table.
     * Add entries to the logging compensation table

  5. **Error handling in the API**
     There needs to be agreement between the API and front-end about how to handle errors in the double entry. We explicitly decided that state should not be maintained in the backend due to network errors.


CURRENT IMPLEMENTATION
======================

The endpoints are:

1. For Students:
`http://localhost:8000/api/v1/programmes/id/assessments/id/students/id/answers/'`

2. For Studentgroups:
`http://localhost:8000/api/v1/programmes/id/assessments/id/studentgroups/id/answers/'`

3. For Institutions:
`http://localhost:8000/api/v1/programmes/id/assessments/id/institutions/id/answers/'`

For entering answers, here is an example API call:

```
curl -H "Content-Type:application/json" -H "Authorization: Token ee71aefc7dd21a3e6e88e0142b1da6a0db298cf8" -X POST -d '[{"answer_score":"1111","answer_grade":"delete_me","active":2,"question":7061,"student":107316},{"answer_score":"2222","answer_grade":"delete_me_now","active":2,"question":3833,"student":107316}]' 'http://localhost:8000/api/v1/programmes/64/assessments/314/students/107316/answers/'
```

For patching answers:

```
curl -H "Content-Type:application/json" -H "Authorization: Token ee71aefc7dd21a3e6e88e0142b1da6a0db298cf8" -X PATCH -d '{"answer_score":"2222","answer_grade":"delete_me_now_forever","active":2,"question":3833,"student":107316}' 'http://localhost:8000/api/v1/programmes/64/assessments/314/students/107316/answers/24153185/'
```

While doing a POST request, the `doube_entry` field on the Answer records being created will be set to 1. (So the value of 1 means that 1 person has entered the answer)

Whenever a PATCH request is done, the `double_entry` field on the corresponding Answer record is set to 2. (So the value of 2 means that 2 people have entered the answer)