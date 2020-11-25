# Workflow Rollback

## Which parts of a running workflow requires to be rolled back?
## Rollback condition, running tasks or approved task 
## which users can a workflow rollback


# Subworkflow




### Difference between cancelling and delete a workflow:

 cancelling/ending  a workflow is only finish a workflow, but not 'delete' the workflow.
If you cancel the workflow, the workflow instance doesn't gets deleted and it can process an "end" statement. Something like ProcessInstance.end() or an specific end node in your worklow.

delete a workflow 
If you delete the workflow, the workflow instance physically gets deleted. So no data is present any more and doesn't process anything which should have happened after the step were you delete it.




Normally I don't really use this, I use it more on tasks itself rather than on the entire workflow. If I have a transition or something similar then I would just call end or a node before end and do whatever I like.


