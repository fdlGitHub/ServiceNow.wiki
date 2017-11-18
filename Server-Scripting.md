* [Evaluate a script](https://github.com/fdlGitHub/ServiceNow/wiki/Scripting/_edit#evaluate-a-script)
* [Impersonate a user in a script](https://github.com/fdlGitHub/ServiceNow/wiki/Scripting#impersonate-a-user-in-a-script)


***

## Evaluate a script
The method **eval(<STRING_TO_BE_EVALUATED>)** is deprecated. It was replaced by the GlideEvaluator ServiceNow object.

Service Now Documentation : [GlideScopedEvaluator](https://developer.servicenow.com/app.do#!/api_doc?v=kingston&id=r_ScopedGlideEvaluatorEvaluateScript_GlideRecord_String_Object)

### Example :
    var answer = '';
    var evaluator = new GlideScopedEvaluator();
    
    var parms = {};
    parms.key1 = 'value1';
    
    var gr = new GlideRecord('incident');
    gr.short_description = "gs.info('Evaluated Script')";
    answer = evaluator.evaluateScript(GlideRecord, Field_Name, parms);
    
    gs.info(answer);


***
## Impersonate a user in a script

    var currentUser = gs.getUserID();
    // Replace <USER_SYS_ID> with the sys_id of the user you would like to impersonate
    gs.getSession().impersonate('<USER_SYS_ID>');
    // Do something
    
    // Go back to the previous user
    gs.getSession().impersonate(currentUser);


***
## Multiple Include Script Include

***
## Force an update on record(s)

You can update records (run Business Rules) without updating a field. To do it, you need to use the setForceUpdate methog of the GlideRecord object.

    // Replace <TABLE_NAME> by the name of a table (e.g : incident)
    var tableGR = new GlideRecord('<TABLE_NAME>');
    // Apply a query if necessary
    tableGR.query();
    while(tableGR.next()) {
        tableGR.setForceUpdate(true);
        tableGR.update();
    }