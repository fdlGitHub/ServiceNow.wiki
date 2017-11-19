* [Check if a field is visible on a form](https://github.com/fdlGitHub/ServiceNow/wiki/Client-Scripting/#check-if-a-field-is-visible-on-a-form)
* [Set reference fields](https://github.com/fdlGitHub/ServiceNow/wiki/Client-Scripting#set-reference-fields)
* [Get the display value of a reference field present on a form](https://github.com/fdlGitHub/ServiceNow/wiki/Client-Scripting#get-the-display-value-of-a-reference-field-present-on-a-form)

***

## Check if a field is visible on a form

    g_form.isDisplayNone(g_form.getGlideUIElement('<Field_Name>'), g_form.getControl('<Field_Name>'));


***
## Set reference fields

To limit client/server communication and keeping a good user experience, when you set the value of a reference field, set also the display value.

    g_form.setValue('<Field_Name>', <SYS_ID>, <Display_Value>);

***
## Get the display value of a reference field present on a form

    g_form.getDisplayBox('<Field_Name>').value

***
## Check if field is present on a form 

    g_form.getControl('<Field_Name>')