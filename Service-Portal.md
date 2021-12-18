* [Pages and Widgets visibility limitation](https://github.com/fdlGitHub/ServiceNow/wiki/Service-Portal#pages-and-widgets-visibility-limitation)
* [Get the Scope of an element](https://github.com/fdlGitHub/ServiceNow/wiki/Service-Portal#get-the-scope-of-an-element)
* [Remove duplicates into notifications](https://github.com/fdlGitHub/ServiceNow/wiki/Service-Portal#remove-duplicates-into-notifications)
* [JS Libraries](https://github.com/fdlGitHub/ServiceNow/wiki/Service-Portal#js-libraries)

***
## Pages and Widgets visibility limitation
By default, pages and widgets are accessible depending on the role assigned on them. There 2 plugins, uninstalled by default, that can allow administrators to have an advanced configuration.

    Service Portal - Restricted Pages (com.glide.service-portal.pages.restricted)
    Service Portal User Criteria Support (com.glide.service-portal.user-criteria)

***
## Get the Scope of an element

    angular.element($(<UNIQUE_IDENTIFIER>)).scope();

***
## Remove duplicates into notifications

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

***
## JS Libraries
### GoJS
/scripts/libs/gojs/1.7/gojs.js
#### London / Madrid / New-York / Orlando / Paris / Quebec / Rome
  > * [GoJS 1.7.22](https://gojs.net/)

### Highstock
/scripts/glide-highcharts.js
#### Rome
  > * [Highstock 8.2.2](https://www.highcharts.com/)

#### Paris / Quebec
  > * [Highstock 8.0.4](https://www.highcharts.com/)

#### New-York / Orlando
  > * [Highstock 6.1.3](https://www.highcharts.com/)

#### Madrid
  > * [Highstock 6.1.0](https://www.highcharts.com/)

#### London
  > * [Highstock 5.0.7](https://www.highcharts.com/)