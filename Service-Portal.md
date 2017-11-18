## Remove duplicates entry in Service Portal Notification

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