// Hide title on a form
$j($j('[tab_caption="Contact Information"]').find('.row')[2]).css('display', 'none');


Scheduled import 
var gdt = new GlideDateTime();
var date = gdt.getDate();

var morning = new GlideDateTime();
var evening = new GlideDateTime();

morning.setDisplayValue(date + " 05:00:00");
evening.setDisplayValue(date + " 22:00:00");

if(gdt.getDayOfWeekLocalTime() == 6 || gdt.getDayOfWeekLocalTime() == 7) {
	// Week-end
	answer = false;
}
else {
	if(gdt.compareTo(morning) != 1 ||  evening.compareTo(gdt) != 1) {
		// Night
		answer = false;
	}
}



                        var client=new XMLHttpRequest();
			client.open("get", "/api/now/table/sys_properties?sysparm_query=name=scm.easy_solution.url");
			
			client.setRequestHeader('Accept', 'application/json');
			client.setRequestHeader('Content-Type', 'application/json');
			client.setRequestHeader('X-UserToken', window.g_ck);
			
			client.onreadystatechange = function() { 
				if (this.readyState == 4 && this.status == 200) {
					this.response = JSON.parse(this.response);
					url = this.response.result[0].value;
				}
			};
			client.send();



var imageGR = new GlideRecord('db_image');
imageGR.initialize();
imageGR.name = 'support2.png';
imageGR.category = 'kb'; // Knowledge Management
var imageId = imageGR.insert();


var sm = new sn_ws.RESTMessageV2();
sm.setHttpMethod('get'); 
sm.setRequestHeader("Accept", "application/octet- stream"); 
sm.setBasicAuth('username', 'password'); 

// Set the EndPoint with the relative Attachment URI
sm.setEndpoint('endpoint');
// Set where the answer will be saved, and the name of the attachment
sm.saveResponseBodyAsAttachment('db_image', imageId, 'image');

// Run the Web Service
var res = sm.execute(); 
gs.print(res.getStatusCode());

gs.print(res.getResponseAttachmentSysid());

var attachmentGR = new GlideRecord('sys_attachment');
attachmentGR.get(res.getResponseAttachmentSysid());
attachmentGR.table_name = 'ZZ_YYdb_image';
attachmentGR.content_type = 'image/png';
attachmentGR.update();

var imageGR = new GlideRecord('db_image');
imageGR.get(imageId);

gs.print(imageGR.image.getDisplayValue()); // Result is sys_id.iix



Decode encoded username:password value
    GlideStringUtil.base64Decode('username:password')
Encode username:password value
    GlideStringUtil.base64Encode('username:password')




    var attachmentGSA = new GlideSysAttachment();
    
    sysAttachmentGR = new GlideRecord('sys_attachment');
    sysAttachmentGR.addQuery('table_name', 'x_74897_tkt_tpl_configuration');
    sysAttachmentGR.addQuery('table_sys_id', 'b42846b0db88030044edd421cf96191f');
    sysAttachmentGR.orderBy('sys_created_on');
     sysAttachmentGR.query();
     if(sysAttachmentGR.next()) {
	gs.debug(attachmentGSA.getContent(sysAttachmentGR));
     }

	var streamLoader = new GlideStreamLoader();
	streamLoader.loadXML(this._reponseBody);
	



Populate list collector
function onChange(control, oldValue, newValue, isLoading) {
            if (isLoading || newValue == '') {
                        return;
            }
            
   //Type appropriate comment here, and begin script below
            if(g_form.hasField('u_notificator')) {
                        var ga = new GlideAjax("global.SCMeServiceAJAX");
                        ga.addParam("sysparm_name", "getNotificators");
                        ga.addParam("sysparm_affected_service", newValue);
                        ga.getXML(ajaxResponse);
            }
            
            function ajaxResponse(serverResponse) {
                        // get favorite elements
                        var notificators = serverResponse.responseXML.getElementsByTagName("notificator");
                        
                        var ids = [];
                        var displayValues = [];
                        
                        for(var keyNotificator = 0; keyNotificator < notificators.length; keyNotificator++) {
                                    ids.push(String(notificators[keyNotificator].getAttribute("value")));
                                    displayValues.push(String(notificators[keyNotificator].getAttribute("name")));
                        }
                        
                        g_form.setValue('u_notificator', ids.join(','), displayValues.join(','));
            }
}
