Loading UI Script / Style sheet in UI Page



<!--  8f925fb724a72200f127f3f7fdc87b7a is the sys_id of Style Sheet name "(SCM) Style Sheet for Select Affected CI pop-up" -->
	<g:evaluate var="jvar_list_style_sheets" object="true" expression="new Array('8f925fb724a72200f127f3f7fdc87b7a');"/>
	
	<j:forEach items="${jvar_list_style_sheets}" var="jvar_style_sheets">
		<!-- We call Style Sheets. It's an obligation for realize the design -->
		<g:evaluate var="jvar_is_valid_style_sheet">
			var StyleSheetGR = new GlideRecord('content_css');
			StyleSheetGR.get("${jvar_style_sheets}");
		</g:evaluate>
		<j:if test="${jvar_is_valid_style_sheet}">
			<!--  Creating command lines to load the CSS file.
			  Nb: Style Sheets are loaded into the browser cache. We move the date of update files for that the browser always use the most recent version of the files. -->
			  <link type="text/css" rel="stylesheet" href="${StyleSheetGR.getUniqueValue()}.cssdbx?v=${StyleSheetGR.sys_updated_on.getGlideObject().getNumericValue()}" />
		</j:if>
	</j:forEach>
	


Import Angular into UI Page

	<!-- importing angular framework from the SN system -->
        Helsinki : <g:requires name="scripts/angular_includes_1.4.js" includes="true" />
        Jakarta :  <g:requires name="scripts/angular_includes_1.5.11.js" includes="true" />


Formatter -> Get current record




	<!-- Récupération des paramètres passé lors de l'appel de l'UI Page -->
	<g:evaluate var="jvar_task_id" expression="RP.getWindowProperties().get('task_id')" />