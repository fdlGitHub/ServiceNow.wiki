Check if field is present on the form
if (g_form.getControl('location')) {
    g_form.setValue('location', caller.location);

Check if field is displayed
 g_form.isDisplayNone(g_form.getGlideUIElement('u_affected_user'), g_form.getControl('u_affected_user'))

Check email
isEmailValid(callerEmail)


Multiple Include Script Include


Force Update on record
var tableGR = new GlideRecord('TABLE_NAME');
tableGR.query(); 
while(tableGR.next()) { 
    tableGR.setForceUpdate(true); 
    tableGR.update(); 
}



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

getRefRecord()

Reference Fields
g_form.setValue('u_affected_user', g_form.getValue(‘contact’), g_form.getDisplayBox('contact').value);

Impersonating
gs.getSession().impersonate('51174e3e30e5f40044022fa6ea2cebad');
gs.print(gs.getUser().getFullName());
gs.getSession().impersonate('e262dec62090410099a381b9e39ff768');
gs.print(gs.getUser().getFullName());

Check if date is in schedule
var sched = new  GlideSchedule('0bcff0d12c126200f12730bcff50c742'); //this is OOB schedule for US holidays (and yesterday is holiday as labor day)
var inSched = sched.isInSchedule(new GlideDateTime());

// Service Portal Notifications

            $rootScope.$on("$$uiNotification", function(event, notifications) {
                        event.stopPropagation();
                        var newNotifications = function (array) {
                                    var uiNotification = {};
                                    return array.filter(function (obj) {
                                               var container = obj.message + '|' + obj.type;
                                               if (!uiNotification[container]) {
                                                           uiNotification[container] = true;
                                                           return true;
                                               }
                                    });
                        }(notifications);
                        
                        $rootScope.$broadcast("$$uiNotification.dismiss");
                        $rootScope.$broadcast("$$uiNotification", newNotifications);
            });
