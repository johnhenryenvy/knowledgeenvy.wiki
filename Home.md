# Welcome to the Knowledge Envy Wiki!
This is a Knowledge Envy Wiki!.
It's a constantly evolving document describing best practices 

##Table of Contents
- Best Practices
- Code Samples

### Tips
These are best practices that we've come up with for developing tests.

#### Certification
Get Optimizely certified! You'll thank yourself!

#### Global Objects
Create top-level objects with unique names to avoid collisions between experiments.

experiment:
```javascript
window.uniqueExperimentName = {};
window.uniqueExperimentName.start = function(){
  //Do Stuff
};

```

variation:
```javascript
window.uniqueExperimentName.start();
```


#### Global Window Object

###Waiting for elements to appear on page
Do not wait an arbitrary amount of milliseconds to start an experiment using setTimeout.
While this may allow for some elements to load, this is an arbitrary number
and if the network is slow, it may not be enough time and the variation will fail.

  - Example : Avoid this:

  ```javascript
  var start = function(){
  		//TODO: variation code
  };
  setTimeout(start, 5000);//Avoid starting after an arbitrary amount of time
  ```
Instead, wait for specific elements to load using setInterval

  - Example : Do this instead:

  ```javascript
  var interval = clearInterval(){//Make sure to set an interval so it can be cleared
  	var hasElementLoaded;
  	//TODO: Check if element has loaded
  	if(hasElementLoaded){
  		clearInterval(interval);//Make sure to clear the interval. Otherwise, this can lead to performance issues.
  		start();
  	}
  }
  ```

####Adding Behavior to elements not yet on page
If you need to add add behavior to an object that will appear on the page later,
there is no need to wait.

  - Example : Avoid this:

  ```javascript
  var action = function(){};
  setTimeout(function(){
  	$('.button').click(action);
  },5000);
  ```

Use $(document).delegate to add behavior instead

  - Example : Do this instead:

  ```javascript
  $(document).delegate('.button','click', action);

  ```

Note: not all events work. For instance, $(document).delegate('input[type=checkbox]','change', action) will not work, but $(document).delegate('input[type=checkbox]','change', action) will.

###Positioning for multiple screen sizes

If something is affixed to the side of the screen, consider what might happen when the screen size is changed;
I've seen a few examples of things that are affixed to the right of the screen, and they look fine until the screen is made smaller.
At which point, the item's position changes because of the window width.

  - Example: Anchoring right

  ```css
    .item{
    	position : absolute;
    	right : 10px;
    }
  ```

Alternatively, anchoring to the center doesn't have this effect.
In many cases, we'll want to position something relative to the center of a window.
To do that set the "left" property to 50%, and push it to the right by setting the "left-margin" property.

  - Example: Anchoring center (right)

  ```css
  .item{
  	position : absolute;
  	left : 50%;
  	margin-left: 300px;
  }
  ```

You can also anchor something to the left of the center. Set the "right" to 50% push it to the left by setting the "right-margin" property.
  - Example: Anchoring center (left)

  ```css
  .item{
  	position : absolute;
  	right : 50%;
  	margin-right: 300px;
  }
  ```

Note: sometimes anchoring to the right is what you should do.
Try to determine what you should do by changing the size of your screen and seeing
what it does to the experiment.

### Code Samples

#### Set location
Set the location of the current window.

```javascript
window.location.href = '<new location>';
```

#### Get Parameters (jQuery Plugin)
Get read parameters from search query, hash string, or both!
 - [View gist](https://gist.github.com/johnhenryenvy/b8942ee433eded4785ae)

#### Initialize Conditionally (jQuery Plugin)
Run a function based on a number of conditions.
 - [View gist](https://gist.github.com/johnhenryenvy/0ba6a9cd3f9cfd18dd75)

