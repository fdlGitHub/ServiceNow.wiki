* [Get the Scope of an element](https://github.com/fdlGitHub/ServiceNow/wiki/Service-Portal#get-the-scope-of-an-element)
* [Remove duplicates into notifications](https://github.com/fdlGitHub/ServiceNow/wiki/Service-Portal#remove-duplicates-into-notifications)
* [JS Libraries](https://github.com/fdlGitHub/ServiceNow/wiki/Service-Portal#js-libraries)

## Get the Scope of an element

    angular.element($(<UNIQUE_IDENTIFIER>)).scope();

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

## JS Libraries
#### Paris
  > * [GoJS 1.7.22](https://gojs.net/)
  > * [Highstock 8.0.4](https://www.highcharts.com/)

#### New-York / Orlando
  > * [GoJS 1.7.22](https://gojs.net/)
  > * [Highstock 6.1.3](https://www.highcharts.com/)

#### Madrid
  > * [GoJS 1.7.22](https://gojs.net/)
  > * [Highstock 6.1.0](https://www.highcharts.com/)

#### London
  > * [GoJS 1.7.22](https://gojs.net/)
  > * [Highstock 5.0.7](https://www.highcharts.com/)