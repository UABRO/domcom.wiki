# Create new component

```js

DC.create({
	// pass an object as argument
	// with properties and methods of component
});

```

`DC.create` returns a new component, so you can assign it to some variable.
Let's create a component that represents a button with click event.

```js

var button = DC.create({
	eltype: 'button',// set type 'button' for basic element
    events: {// list of events
    	click(){
        	// code to execute
        	console.log('you just clicked a button!');
        }
    }
});

```

You can pass a function to `DC.create` method. In this case a passed function will be executed immediately (IIFE design pattern).

```js

var button = DC.create(function(){
	var number = 0;
	// return properties and methods of component
	// this is required part of the function
	return {
		eltype: 'button',
	    events: {
	    	click(){
	    		number++;
	        	console.log('number is ' + number);
	        }
	    }
    }
});

```