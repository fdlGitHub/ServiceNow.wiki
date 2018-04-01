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

## Get the Scope of an element

    angular.element($(<UNIQUE_IDENTIFIER>)).scope();