## DITA-OT Docs Call — October 6, 2016

### Contents

- [Attendance](#attendance)
- [OT project status updates ](#ot-project-status-updates)
- [New issues since last call](#new-issues-since-last-call)
- [Fixed issues since last call](#fixed-issues-since-last-call)
- [Project planning board review ](#project-planning-board-review)
- [Discussion](#discussion)

<!-- end toc -->

### Attendance

* Kris
* Leigh
* Roger
* Shane

Today it was our pleasure to welcome Leigh White, DITA Specialist at IXIASOFT and author of _DITA for Print: A DITA Open Toolkit Workbook_ as a first-time attendee.

We're very happy that Leigh is interested in contributing to the DITA-OT documentation and look forward to her ideas, insight, and fresh look at the docs.

### OT project status updates 

The DITA-OT contributor call was held immediately prior to the docs call.
Meeting minutes are available at <https://github.com/dita-ot/dita-ot/wiki/Meeting-minutes-2016-10-06>.

* The 2.3.3 maintenance version was finalized on Sunday, September 25.  
  See <http://www.dita-ot.org/2.3/release-notes> for details.
  For docs changes, see <https://github.com/dita-ot/docs/compare/2.3.2...2.3.3>.

### New issues since last call

[4 new issues](https://github.com/dita-ot/docs/issues?utf8=%E2%9C%93&q=created%3A2016-07-07..2016-10-06) were created since the last call.

- [ ] #[104][] – [Explain HTML5 parameter extension points][104]
- [x] #[105][] – [Remove `dita.preprocess.reloadstylesheet.topicpull` from "Common parameters"][105]
- [ ] #[106][] – [Revise `dita` command description w/ new argument syntax][106]
- [ ] #[107][] – [Add DCO requirement to contribution info][107]

### Fixed issues since last call

A total of [3 issues](https://github.com/dita-ot/docs/issues?utf8=%E2%9C%93&q=closed%3A2016-07-07..2016-10-06+) were closed.

- [x] #[89][] – [Explain outputFile.base][89]
- [x] #[101][] – [Undocumented AHF Properties][101]
- [x] #[105][] – [Remove `dita.preprocess.reloadstylesheet.topicpull` from "Common parameters"][105]

Roger and Jarno resolved all three on Monday, August 29 during their Helsinki Hackathon.

### Project planning board review 

The docs issue tracker at <https://github.com/dita-ot/docs/issues> currently lists 23 open issues, 55 closed (no open pull requests).

Rather than assigning priority labels to issues, we have begun using GitHub's new **Projects** boards, which provide Kanban-like project planning boards to categorize issues by status, priority, etc.

Currently, we have one board set up for the [2.4 Release][24]. This board provides a status overview for the issues currently scheduled for release with the 2.4 milestone.

#### Migration info

In addition to the open issues on the board, one of the focus areas for the next few weeks will be further revisions to the [migration topics](http://www.dita-ot.org/dev/dev_ref/migration.html).

Leigh has been aggregating information related to the plug-in migration process in preparation for the new edition of her book, which is already at the publishers and tentatively scheduled for release at DITA-OT Day. While migration is not the primary focus of the book, some of this information may prove useful for the documentation.

- [x] Roger will create a new docs issue to [update the info on Leigh's book][108] (#[108][])

#### FAQ

We reminded ourselves of the consensus on Radu's FAQ idea #[94][] from our [June call](https://github.com/dita-ot/docs/wiki/Meeting-minutes-2016-06-02), in which we agreed *”…it would be good to include in docs, perhaps under Getting Started”*.

Shane mentioned he has recently implemented FAQs for another project as a simple collection of topic stubs with just titles and short descriptions. This approach seems like a good fit for this scenario, especially if extended with related links that point from each question-and-answer topic to additional resources in the docs.

#### Extension point listings

Roger is still working on revising the extension point topic generation mechanism to create separate topics for each plug-in, rather than a single topic with all extension points. The topics that group extensions by plug-in would augment the current manually written topics that group extensions by their purpose.

Shane has some local work-in-progress on extension points that he hopes to revisit and share soon as a basis for further discussion/revisions.

#### Top-level “book” structure

Though we still plan to revise the top-level structure of the docs to remove the outdated _User Guide_ and _Developer Reference_ groupings, we'll postpone this task until after the 2.4 release.

### Discussion

For Leigh and others who are just joining us and not yet familiar with Git, we have several resources on our project conventions, setting up your working environment, and getting up to speed w/ Git:

* The docs project [ReadMe][1]
* Our [coding guidelines][5] 
* [Git workflow][6] 

We're always looking to improve our onboarding information for new contributors, so any feedback on these resources is welcome.

#### Group call alternatives

Brief discussion on alternatives to WebEx for future docs calls: Shane mentions Google Hangouts, with which Kris has had poor experience in the past. GoToMeeting might be an option (already used by oXygen for OT contributor calls). 

Slack offers group calls, but only for paid plans, which are also required to preserve history beyond the 10,000 message limit for free plans _(which we already exceed)_.

Would need to compare pricing for paid plan w/ cost of commercial group calling options.

- [ ] Kris offers to inquire whether Slack offers plans for open-source projects. 

_(Their website mentions a [Slack for Nonprofits](https://get.slack.help/hc/en-us/articles/204368833-Slack-for-Nonprofits-program) program, but this seems to require charitable status with the IRS.)_

---

Created 2016-10-06 15:03 

---

[1]: https://github.com/dita-ot/docs/blob/develop/README.md
[5]: https://github.com/dita-ot/docs/wiki/Coding-guidelines
[6]: https://github.com/dita-ot/docs/wiki/Git-workflow
[24]: https://github.com/dita-ot/docs/projects/1
[89]: https://github.com/dita-ot/docs/issues/89
[94]: https://github.com/dita-ot/docs/issues/94
[101]: https://github.com/dita-ot/docs/issues/101
[104]: https://github.com/dita-ot/docs/issues/104
[105]: https://github.com/dita-ot/docs/issues/105
[106]: https://github.com/dita-ot/docs/issues/106
[107]: https://github.com/dita-ot/docs/issues/107
[108]: https://github.com/dita-ot/docs/issues/108
