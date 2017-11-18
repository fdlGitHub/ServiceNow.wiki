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
    answer = evaluator.evaluateScript(GlideRecord Object, Field name of the GlideRecord, parms);
    
    gs.info(answer);
	