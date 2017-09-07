
The items below appeared on the _“Backlog for the DITA OT documentation”_ wiki page in the parent `dita-ot` repository _(last edited there on May 12, 2013)_.

## Old Backlog Items

This page originally served as an internal ToDo list for the documentation team. Now that the documentation source files are tracked in a separate [docs submodule][docs], the remaining tasks from this list have been ported to [dita-ot/docs/issues][1] on GitHub, so we can keep track of them along with other issues.

* Topic that discusses the DITA and DITA-OT features that are used in the DITA-OT documentation (keys and key references, filtering, subjectScheme classification for controlling available attributes, etc.) #[50][]
* Add discussion of chunking to the _User Guide_ #[51][]
* Add topic that lists books about DITA and the DITA-OT to the _DITA and DITA-OT Resources_ section #[52][]
* Index the topics #[53][]
* Redo graphic in _Developer Reference_ #[54][]
* Add a plug-in that contains style sheets for the DITA-OT PDF


## 2014 Proposals

During DITA Europe 2014, we discussed several ideas on how to improve the documentation, including:

- [x] Fix subject scheme map ([PR #1796][1796])
- [x] Split the documentation into a dedicated subrepository to facilitate contributions by less technical users
- [x] Update build scripts to be independent of main `dita-ot` repo #[3][]
- [x] Discuss & agree on coding conventions for authoring  
    _(120 character line length, IBM Style Guide)_
- [x] Create oXygen project to store project settings like line wrapping, etc. #[14][]
- [x] Set up transformation scenarios in oXygen to simplify output generation
- [x] Prune unreferenced topics & resources #[15][]
- [x] Refactor filenames & folders for consistency _(use `.dita` extension, etc.)_
- [x] Standardize terminology: "transtype" vs. "transform(ation) type"
- [x] Merge & build on work-in-progress from Kris #[21][]
- [x] Review links between various sources of project information  
    _(READMEs, wikis & project website)_ & other DITA resources per [OT #1807][1807]
- [ ] Apply new DITA 1.3 spec style guide to `docs` where relevant
- [ ] Implement Schematron rules to enforce rules we decide on

Ideas are listed above to serve as a basis for discussion. 

---

 [1]:   https://github.com/dita-ot/docs/labels/backlog
 [3]:   https://github.com/dita-ot/docs/issues/3
[14]:   https://github.com/dita-ot/docs/issues/14
[15]:   https://github.com/dita-ot/docs/issues/15
[21]:   https://github.com/dita-ot/docs/issues/21
[50]:   https://github.com/dita-ot/docs/issues/50
[51]:   https://github.com/dita-ot/docs/issues/51
[52]:   https://github.com/dita-ot/docs/issues/52
[53]:   https://github.com/dita-ot/docs/issues/53
[54]:   https://github.com/dita-ot/docs/issues/54
[docs]: https://github.com/dita-ot/docs
[1796]: https://github.com/dita-ot/dita-ot/pull/1796
[1807]: https://github.com/dita-ot/dita-ot/issues/1807
