Welcome to the course-github-org-tool wiki!

# Papers

* Nick Brown
* Hunter Laux

# Current Status

* The github repo <https://github.com/project-anacapa/course-github-org-tool> contains code for
   a tool that allows students to sign up for a course.   It is also the webapp that processes
   github webhooks that inform anacapa grader about events in the workflow.

* We also have two other important github repos

   *  <https://github.com/project-anacapa/anacapa-jenkins-lib> 
      that contains the code for the Jenkins scripts (written in Groovy)
   *  <https://github.com/project-anacapa/anacapa-jenkins-api> that contains code for a Ruby gem
      that is required by the Ruby code in course-github-org-tool 


# Technologies

These are some technologies/systems that you will need to be familiar with to contribute to Anacapa Grader:

* legacy submit.cs (in order to understand what functionality we are trying to replace)
* Ruby on Rails (since the course-github-org-tool is a Rails application)
* the Github API (since the course-github-org-tool works with that API to communicate with Github)
* Jenkins (the open source Continuous Integration system that is the "back end" of the new autograder) 
* Groovy (a scripting language used by, among other things, Jenkins, for writing scripts.)

# Legacy Servers

* https://submit.cs.ucsb.edu is the main web server for the legacy submit system.
* `csil-submit1.cs.ucsb.edu`, `csil-submit2.cs.ucsb.edu` are the worker systems used by the legacy submit.cs system.

# New Servers

