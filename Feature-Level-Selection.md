Feature Level Selection will be controlled from a file called `features.yml`

Here is sample syntax for that file, showing two features and two feature levels.


# Feature Levels for Anacapa

Below are a series of feature descriptions for [course-github-org-tool](https://github.com/project-anacapa/course-github-org-tool). Each
section describes what functionality is included (as well as the dependencies) with each feature.

Suppose we have these four feature toggles:

* Feature: `anacapa_repos` 
* Feature: `groups`
* Feature: `crash_lists`
* Feature: `jenkins_autograding`

And suppose we only have three feature levels defined so far:

* one with no feature toggles selected
* a second one that only has `anacapa_repos` selected
* a third one that has both `anacapa_repos` and `groups selected 
