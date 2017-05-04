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

These features are specified (already) in the `config/app.yml`

Something link this (perhaps?  TODO: check this...)

```yml
features: 
   - anacapa_repos
   - groups
   - crash_lists
   - jenkins_autograding
```

Suppose we only have three feature levels defined so far:

* `fl00_baseline`: one with no feature toggles selected
* `fl01_anacapa_repos_only`: a second one that only has `anacapa_repos` selected
* `fl02_anacapa_repos_and_groups`: a third one that has both `anacapa_repos` and `groups` selected 

Then features.yml can refer to the

```yml

feature_levels:
   fl00_baseline: 
      desc: "Basic functionality"
      features: []
   fl01_anacapa_repos_only: 
      desc: "Tracks, lists repos by naming conventions"
      features:
         - anacapa_repos
   fl02_anacapa_repos_and_groups:
      desc: "Naming conventions and groups"
      features:
         - anacapa_repos
         - groups

```

We should add a UI page that allows admin users of the Rails App to choose from among the feature levels.

It may be a drop down, or a radio button list, as the implementer sees fit.   The `desc` field may be used to help the user understand, either as a tool tip, or a separate column, or whatever works.