
### Concerns
* Handling use of AI in code generation within the “community”
* How to handle submission from outside the organization
* Question of building trust that can lead to complacency in reviews resulting in eventual virus injection

### THOUGHTS
* Omni Routes for free agent use and adversarial review with diff agent
* Request declaration of AI usage in PR (and which agent was used)
* Request affiliation for PRs from new people 
* Provide good prompt suggestions for common tasks (eg create a model)
* Provide LLM agnostic information.
  * See how Omni Routes handles this
  * Provide basic information in agent files (md?)
    * Keep PR’s “contained”
    * Maintainable code bias
    * SasView conventions (see ADRs)
    * Basic code structure (possibly as a “graph)
    * Location
      * In each repo? Where does overall info go?
      * Different “md files” in different packages?* Request that PR’s submitted using AI generated code have had an adversarial review of the PR done prior to submission
* Reviewers may use AI adversarial reviews of the PR as a first past and/or triage of PRs depending on the complexity of the PR. If the results raise many * concerns the reviewer can ask that those be addressed before actually reviewing
* Merging requires a human reviewer and approver 

