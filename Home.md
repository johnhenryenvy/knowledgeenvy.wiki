# Welcome to the Knowledge Envy Wiki!
This is a Knowledge Envy Wiki!.
It's a constantly evolving document describing best practices 

##Table of Contents
- Best Practices
- Code Samples

### Tips
These are best practices that we've come up with for developing tests.
#### Certification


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

