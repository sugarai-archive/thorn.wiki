TODO FOR BOB:

* Use the borg pattern to prevent issues where agent v10 and agent v11 separately refresh, leaving the other unusable
* Change cachedAgents to look something like this:


    {
        jon: {
            'v10': <Agent instance>,
            'v11': <Agent instance>
        } 
    }

and change Agent.on to not create 5000 clones if you use Agent.on more than once with the same version