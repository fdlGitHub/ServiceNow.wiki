##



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

