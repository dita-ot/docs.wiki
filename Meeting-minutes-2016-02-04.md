## DITA-OT Docs Call — February 04, 2016

### Contents

- [DITA-OT Docs Call — February 04, 2016](#ditaot-docs-call-february-04-2016)
    - [Attendance](#attendance)
    - [New contributors](#new-contributors)
    - [OT project status updates (recent releases, upcoming plans)](#ot-project-status-updates-recent-releases-upcoming-plans)
    - [New issues & pull requests since last call](#new-issues-pull-requests-since-last-call)
    - [Fixed issues & pull requests since last call](#fixed-issues-pull-requests-since-last-call)
    - [Backlog review ](#backlog-review)
    - [Issue prioritization _(focus areas for next few weeks)_](#issue-prioritization-focus-areas-for-next-few-weeks)
    - [Other topics _(questions, suggestions, discussion)_](#other-topics-questions-suggestions-discussion)

<!-- end toc -->


### Attendance

* Juliane
* Magda
* Nick
* Roger
* Sebastien
* Shane

### New contributors

As of this call, we have 9 contributors.

Welcome aboard and many thanks to Shane Taylor, who submitted 3 pull requests since the last call.

### OT project status updates (recent releases, upcoming plans)

* DITA-OT 2.2.2 was released, with 2 main fixes per
  <http://www.dita-ot.org/dev/release-notes/index.html>
  1. Shortdescs from bookmaps w/ BASIC chapter layout #2023
  2. Windows Ant bug #2172

* DITA-OT 2.2.3 maintenance release planned with further 2.2 bugfixes

* Development docs at <http://www.dita-ot.org/dev/> have new features,  
  serve as a prototype for new WebHelp output: 
    1. Bootstrap Sass for additional styling options (see note styles, etc.)
    2. Dynamic ToC can be expanded & collapsed independent of current topic
    3. Topic finder: press `t` to filter the list of topic titles
    4. Keyboard shortcuts help: press `?`

### New issues & pull requests since last call

<!-- 
8 New Issues & PRs `created:2016-01-07..2016-02-04 `

<https://github.com/dita-ot/docs/issues?utf8=%E2%9C%93&q=created%3A2016-01-07..2016-02-04>
-->

#### 3 New Pull Requests

* [Info for the dita command, properties files, migrating ant builds](https://github.com/dita-ot/docs/pull/62) #62 by Shane 
* [Generate annotated samples/template.properties file](https://github.com/dita-ot/docs/pull/60) #60 by Shane
* [Add samples files from the OT repo refactoring](https://github.com/dita-ot/docs/pull/58) #58 by Shane

#### 5 New Issues

* [Mention plugin.rnc in the docs](https://github.com/dita-ot/docs/issues/61) #61 by Stefan 
* [Update “Tested platforms and tools”](https://github.com/dita-ot/docs/issues/59) #59 by Roger 
* [The docs should link to the DITA generator](https://github.com/dita-ot/docs/issues/57) #57 by Stefan 
* [Troubleshooting builds](https://github.com/dita-ot/docs/issues/56) #56 by Shane 
* [Expand extension point descriptions](https://github.com/dita-ot/docs/issues/55) #55 by Roger 

### Fixed issues & pull requests since last call

<!-- 4 Fixed Issues & PRs `closed:2016-01-07..2016-02-04 `

<https://github.com/dita-ot/docs/issues?utf8=%E2%9C%93&q=closed%3A2016-01-07..2016-02-04+>

2 PRs `merged:>=2016-01-07` 

<https://github.com/dita-ot/docs/issues?utf8=%E2%9C%93&q=merged%3A%3E%3D2016-01-07+>
-->

* [Generate annotated samples/template.properties file](https://github.com/dita-ot/docs/pull/60) #60 by Shane
* [Add samples files from the OT repo refactoring](https://github.com/dita-ot/docs/pull/58) #58 by Shane
* [Update references to DITA 1.3 spec](https://github.com/dita-ot/docs/issues/48) #48 by Roger   
* [Certain extension points are not explained anywhere](https://github.com/dita-ot/docs/issues/20) by Radu


### Backlog review 

Currently 20 Open Issues, 30 Closed:  
<https://github.com/dita-ot/docs/issues>

Shane's latest pull request [62](https://github.com/dita-ot/docs/pull/62) currently in review, minor issues to address, should be merged soon.


### Issue prioritization _(focus areas for next few weeks)_

* [Add info on migrating to v2.x](https://github.com/dita-ot/docs/issues/29) #29

    Shane is preparing input, not ready to merge yet.
    Proposes tracking this in a public feature branch rather than develop.
    Sebastien's team @ HERE is gathering migration best practices internally in their wiki, may be able to contribute portions of that as input soon.

* [Troubleshooting builds](https://github.com/dita-ot/docs/issues/56) #56 

### Other topics _(questions, suggestions, discussion)_

Shane asks what markup to use in code examples to highlight inserted/deleted code? Currently using elements from the highlighting domain: `<b>` for insertions and `<line-through>` for deletions, as no more semantically appropriate alternatives seem to be available.

Shane wonders whether we want to highlight known DITA-OT issues in the docs? 

Clearly there are some cases in which project owners may be reluctant to call attention to defects in software, but there are cases where the toolkit may behave differently than users expect, and it might be good to say:

> This doesn't work the way you think it does, it works another way.

Roger suggests this content could be seen as related to troubleshooting information and included somewhere nearby.

Shane creates a new issue to track this task:
<https://github.com/dita-ot/docs/issues/63>

Proposal from Shane for discussion: 

> Many of the issues are quite large in scope. Would more granular issues be easier to work with? I think they would encourage participation and make it easier to track progress. But then, I've grown to like working in Agile with frequent iterations, so maybe it's just me :smiley: 

