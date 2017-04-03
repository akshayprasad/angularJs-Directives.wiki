## Directive Restrictions:

### Directives are defined in the JavaScript file of your AngularJS project and used in the HTML page. It is possible to use    
    AngularJS directives in HTML pages as follows:

1) A(Attribute):<br/>
   HTML looks like this:
   ```js
     <ul>
         <li>User</li>
         <li>Password</li>
         <li restricted>Security</li>
         <li restricted>Encryption</li>
    </ul>
   ```
    
    Directive looks like this:
    ```js
    app.directive("restricted", function() {
    return {
        restrict: 'A',
        link: function(scope, element, attrs) {
        	    var value = true;
	            if (value) {
        	        element.css('display', 'none');
	            }
	      }
	   }
	});
    ```

2) C(Class):<br/>
   HTML looks like this:
   ```js
     <ul>
         <li>User</li>
         <li>Password</li>
         <li class="restricted">Security</li>
         <li class="restricted">Encryption</li>
    </ul>
   ```
 
       Directive looks like this:
    ```js
    app.directive("restricted", function() {
    return {
        restrict: 'C',
        link: function(scope, element, attrs) {
        	    var value = true;
	            if (value) {
        	        element.css('display', 'none');
	            }
	      }
	   }
	});
    ```