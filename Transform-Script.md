** Transform Script

When a line is ignore, transform script onAfter is always executed. To skip the execution of the transform script use the following code :

    if(source.getValue("sys_import_state") === 'ignored')
        return;

Service Now Documentation [Import Set onAfter script runs for ignored rows during transformation ](https://hi.service-now.com/kb_view.do?sysparm_article=KB0563524)