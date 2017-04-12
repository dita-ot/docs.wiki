## DITA-OT Docs Call — April 06, 2017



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
* Peter
* Roger
* Shane

### OT project status updates 

The DITA-OT contributor call was held immediately prior to the docs call.
Meeting minutes are available at <https://github.com/dita-ot/dita-ot/wiki/Meeting-minutes-2017-04-06>.

* DITA-OT 2.4.5 was released on March 27.
  See <http://www.dita-ot.org/2.4/release-notes/>.
* 2.4.6 scheduled for April 18, currently 3 fixes.

### New issues since last call

[8 new issues & pull requests](https://github.com/dita-ot/docs/issues?utf8=%E2%9C%93&q=created%3A2017-03-02..2017-04-06+sort%3Acreated-asc) were created since the last call, only 1 of which is still open:

- [ ] #[136][] – [Document map-first preprocess][136]

The remaining new issues have already been fixed:

### Fixed issues since last call

A total of [7 issues & pull requests](https://github.com/dita-ot/docs/issues?utf8=%E2%9C%93&q=closed%3A2017-03-02..2017-04-06+sort%3Acreated-asc) were closed.

- [x] #[133][] – [Update docs to mention the current way of referring keys][133]
- [x] #[134][] – [Missing 'dita:' prefix in 'new extension point' example][134]
- [x] #[137][] – [plugin-addgeneratedtext references deprecated getString][137]

Of those, [4 were pull requests](https://github.com/dita-ot/docs/issues?utf8=%E2%9C%93&q=merged%3A%3E%3D2017-03-02+) (one each by Robert & Shane, plus 2 new contributors who sent PRs via the oXygen Web Author).

- [x] #[135][] – [Add missing 'dita:' prefix in extension point example #134][135]
- [x] #[138][] – [Quick fix for #133][138]
- [x] #[139][] – [Tweaking technically innacurate (obsolete) info][139]
- [x] #[140][] – [Fixed typo in doc. There was no closing target tag.][140]

### Project planning board review 

The docs issue tracker at <https://github.com/dita-ot/docs/issues> currently lists 19 open issues, 78 closed.

Our [GitHub Projects](https://github.com/dita-ot/docs/projects?sort=name) boards show the status of issues currently associated with each release milestone and serve as the primary planning overview for upcoming releases:

* [2.4.6 Release](https://github.com/dita-ot/docs/projects/7)
* [2.5 Release](https://github.com/dita-ot/docs/projects/3)

### Discussion

#### Indexing

* Roger returns to the idea of indexing input from IA students, using Shane's spreadsheet in Google Docs:
  https://docs.google.com/spreadsheets/d/1SyvjMTIIOu7ICoA16FwX758QnvmWF3nN2K0XP5VNvaw/
* Shane suggests the original spreadsheet can be copied & shared as necessary
* Peter found the resources he lost with his old laptop, hopes to share soon
- [ ] Peter to share his indexing resources 

#### Other topics

Peter asks what implications preprocessing changes will have for docs, discussion on how best to document those. Roger mentions that Robert & Jarno will provide input, Peter might be able to review.

Shane mentions we might want to be more explicit about best practices for extending. This is what you should use the extension points for and this is what you should **NOT** do with them.

#### Shane's search plug-in

Shane has been using the DITA-OT docs build to test a new DITASearch plugin for DITA-OT HTML5 transformations: https://github.com/shaneataylor/ditasearch.

A sample build is available at http://www.taylortext.com/dita-ot-docs/. Shane would appreciate the team's feedback, suggestions during the next docs call.

- [ ] Team to review DITASearch plugin, prepare feedback for next meeting
 
#### Revise top-level documentation structure #[121][]

Shane would like to take a stab at reorganizing the docs to suggest a possible new top-level organization. He views finding the information as the most difficult task users face.

Roger cautions this could require more effort than we may have time for between now and the 2.5 release deadline (May 31). General concern that reorg may expose holes we don't have time to fill. Shane thinks it's still best to start.

Brief discussion on how best to flag any topics that are incomplete. Since `dev` docs are frequently viewed, Roger would prefer to avoid any "under construction" signs, make sure whatever's there makes sense as is, then extend later as time allows.

Shane suggests adding a more visible call to action banner for WIP topics to encourage people to contribute. 

- [ ] Roger to explore options for more visible **Edit this page** links/banners.

---

https://github.com/dita-ot/docs/wiki/Meeting-minutes-2017-04-06

[121]: https://github.com/dita-ot/docs/issues/121
[133]: https://github.com/dita-ot/docs/issues/133
[134]: https://github.com/dita-ot/docs/issues/134
[135]: https://github.com/dita-ot/docs/pull/135
[136]: https://github.com/dita-ot/docs/issues/136
[137]: https://github.com/dita-ot/docs/issues/137
[138]: https://github.com/dita-ot/docs/pull/138
[139]: https://github.com/dita-ot/docs/pull/139
[140]: https://github.com/dita-ot/docs/pull/140


---

Created 2017-04-06 16:14 
