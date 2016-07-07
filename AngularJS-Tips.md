This page provides tips for AngularJS

# Getting and Using a CSFR token
You may need to use one if you are doing an http POST. You need to add

    $httpProvider.defaults.xsrfCookieName = 'csrftoken'
    $httpProvider.defaults.xsrfHeaderName = 'X-CSRFToken'

into the .config section of the javascript file that is going to need the token.

# Show all the scope variables in the console
    console.log($scope);