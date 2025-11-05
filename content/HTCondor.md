links: [[Computing, databases]]
tags: #simulation

# Concept

HTCondor is a batch service for job subscriptions. 

# Resources

Check (http://abpcomputing.web.cern.ch/)

and ask on their mattermost (https://mattermost.web.cern.ch/abpcomputing/channels/town-square)

## DAGMan

"Hack to resubmit jobs":

![[Pasted image 20231208115523.png]]

# Job subscription

I develop a general workflow to submit python scripts into condor. I added it to my henontrack project.

# Commands

Submit a job
~~~condor_submit <subfile>
~~~

Check on the queue
~~~condor_q
~~~


