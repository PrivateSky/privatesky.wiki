# Prerequisites
First we recommend to read and follow the information found on [Setup](https://github.com/PrivateSky/privatesky/wiki/Setup) and [How to web](https://github.com/PrivateSky/privatesky/wiki/How-to-web) wiki pages.

# Short intro
The SWARM concept represents the heart and soul of PrivateSky project. In few words a SWARM is way to program a flow/choreography that implements a business logic capable of being executed on different PSK Nodes in order to complete a task. 

# Let's dive in
To describe a SWARM all we need to do is to call $$.swarms.describe function passing a SWARM name and an prototype object.
```javascript
$$.swarms.describe("swarmName", {});
```
Now the structure of the SWARM prototype object should look something like this
```javascript
{
    public: {},
    secured: {},
    local: {},
    phase1: function(){},
    phase2: function(){}
}
```
Keywords like **public**, **secured** and **local** are used in order to describe the properties of the SWARM and, at the same time, to specify if and in which conditions the properties should be serialized with the SWARM when passing from a PSK Node to another.

The properties description object can look something like this
```javascript
{
    public:{
        property_name:"property_type"
    }
}
```

If in a SWARM phase a new property that is not declared is set then the property is marked by default as **local**.

Now that SWARM phase mention was made, a phase is a function that can take arguments and is modeling a task/login specific to the SWARM.

```javascript
{
    phaseName: function(arg[, arg2, arg3, ...]){
        //swarm phase logic
    }
}
```
A SWARM phase can be part of a list of phases that the SWARM needs to pass in order to complete a specific task or can be used as standalone function that can return directly.

Let's say that we want to write a SWARM that implements an ECHO logic.
```javascript
$$.swarms.describe("Echo",{
    say: function(message){
        this.return(`Echo is saying: ${message}`);
    }
});
```
Basically we just described the **"Echo"** SWARM that has only one phase called **"say"**. The SWARM phase **say** can be called standalone and it returns the **`Echo is saying: ${message}`** to the caller.

The **this.return** call can be made from **async code** if need be. It is not the same as the return of a basic Javascript function, but more like "return of the swarm from the phase".

If no call of the **this.return** is made that the SWARM remains **"in execution"** and no result is return to the caller of the SWARM.

# Split SWARM execution code in different contexts
Let's say that we have an agent that is running in a PrivateSky Node called **"agent/banker"** and and we want to describe a SWARM that requires a phase to be executed by the agent in his own context.
```javascript
    $$.swarms.describe("borrow", {
        public: { collected_amount: "int" },
        local: { 
                 available_amount: {
                                    type: "int",
                                    value:"100"
               }
        },
        start: function(amount){
            this.swarm("agent/banker", "receive", amount);
        },
        receive:function(amount){
            let message = "failed";
            if(this.available_amount >= amount){
                this.collected_amount = amount;
                this.available_amount -= amount;
                message = "success";
            }
            this.return(message);
        };
   });
```
Basically our SWARM will start the execution in the **SYSTEM** environment and then will pass and be executed by our **"agent/banker"**. 

Also as described above in the execution context of **"agent/banker"** a **available_amount** will be defined and instantiated with the value **100**.

# Describe a SWARM using serial/parallel function calls

Sometimes there is a need to make the phases of a swarm to be executed serial or parallel. If that's the case then use the following API for serial:
```javascript
$$.swarms.describe("swarmName", {
   phase1: function(){
      var serial = this.serial(this.result);
      //this.result function will be called once the execution of serial steps/phases are made
      
      serial.phase2(this.progress);
      //the serial.progress function will be called once the phase2 is executed in case there 
      //is a need verify the status of the business logic or gain control of execution in order
      // to change the workflow in case of need. 
      
      serial.phase3(this.progress);
      //once the calls are registered into serial the execution mechanism starts and makes the 
      //real calls in order to ensure the execution order described above.
      //...
   },
   phase2: function(){
      //...
   },
   phase3: function(){
      //...
   },
   progress: function(err, result){
      //...
      //used to ensure that everything goes according to plan and no error occurs

      //if there is need to stop the rest of execution sequence just throw an error.
      //The execution mechanism will capture the error and will call the this.result
      //function with the err object
   },
   result: function(err, result){
      //if err is not null it means that an error was thrown by an execution phase or
      //by the progress function to prevent the rest of execution to take place.

      //...
      //here we have the result and a this.return() can be made.
   }
});
```
For parallel execution the API is similar:
```javascript
$$.swarms.describe("swarmName", {
   phase1: function(){
      var parallel = this.parallel(this.result);
      //this.result function will be called once the execution of parallel steps/phases are made
      
      parallel.phase2(this.progress);
      //the parallel.progress function will be called once the phase2 is executed in case there 
      //is a need verify the status of the business logic or gain control of execution in order
      // to change the workflow in case of need
      
      parallel.phase3(this.progress);
      //once the calls are registered into parallel the execution mechanism starts and makes the 
      //real calls in order to ensure the execution all phases and only then calling this.result function.
      //...
   },
   phase2: function(){
      //...
   },
   phase3: function(){
      //...
   },
   progress: function(err, result){
      //...
      //used to ensure that everything goes according to plan and no error occurs

      //if there is need to stop the rest of execution sequence just throw an error.
      //The execution mechanism will capture the error and will call the this.result
      //function with the err object
   },
   result: function(err, result){
      //if err is not null it means that an error was thrown by an execution phase or
      //by the progress function to prevent the rest of execution to take place.

      //...
      //here we have the result and a this.return() can be made.
   }
});
```
