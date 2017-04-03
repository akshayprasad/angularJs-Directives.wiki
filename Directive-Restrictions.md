## Directive Restrictions:

### Directives are defined in the JavaScript file of your AngularJS project and used in the HTML page. It is possible to  
    use AngularJS directives in HTML pages as follows:

<b>1) A(Attribute):<br/></b>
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

<b>2) C(Class):<br/></b>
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

<b>3) E(Element):<br/></b>
   HTML looks like this:
    ```js
       <user username="User" avatar="Human" reputation="Humanity"></user>
    ```
 
    Directive looks like this:
    ```js
         app.directive("user", function() {
	    return {
        	restrict: 'E',
	        link: function(scope, element, attrs) {
        	    scope.username = attrs.username;
	            scope.avatar = attrs.avatar;
	            scope.reputation = attrs.reputation;
	        },
	        template: '<div>Username: {{username}}, Avatar: {{avatar}}, Reputation: {{reputation}}</div>'
	    }
	});   
    ```

<b>4) M(coMMent):<br/></b>
   HTML looks like this:
   ```js
     <!-- directive:comment -->
   ```
    
    Directive looks like this:
    ```js
       app.directive("comment", function() {
	    return {
	        restrict: 'M',
	        template: '<textarea class="comment"></textarea>'
	    }
	});
    ```