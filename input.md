Check if field is present on the form
if (g_form.getControl('location')) {
    g_form.setValue('location', caller.location);

Check email
isEmailValid(callerEmail)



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

Check if date is in schedule
var sched = new  GlideSchedule('0bcff0d12c126200f12730bcff50c742'); //this is OOB schedule for US holidays (and yesterday is holiday as labor day)
var inSched = sched.isInSchedule(new GlideDateTime());
