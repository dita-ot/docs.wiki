## DITA-OT Docs Call — January 05, 2017



### Contents

- [Attendance](#attendance)
- [OT project status updates ](#ot-project-status-updates)
- [New issues since last call](#new-issues-since-last-call)
- [Fixed issues since last call](#fixed-issues-since-last-call)
- [Project planning board review ](#project-planning-board-review)
- [Discussion](#discussion)

<!-- end toc -->

### Attendance

* Dawn
* Jarno
* Kris
* Peter
* Roger
* Shane

### OT project status updates 

The DITA-OT contributor call was held immediately prior to the docs call.
Meeting minutes are available at <https://github.com/dita-ot/dita-ot/wiki/Meeting-minutes-2017-01-05>.

2 new maintenance versions of DITA-OT have been released since the last call:

* DITA-OT 2.4.1 was released on December 10:

    > The DITA-OT 2.4.1 documentation includes corrections and improvements to existing topics, along with new content.

    > * [Customizing HTML output](http://www.dita-ot.org/2.4/dev_ref/html-customization.html) provides examples that illustrate various
    >   approaches for customizing HTML-based output, including:
    >   - [Adding navigation to topics](http://www.dita-ot.org/2.4/dev_ref/html-customization-navigation.html)
    >   - [Bundling CSS in a custom HTML plug-in](http://www.dita-ot.org/2.4/dev_ref/html-customization-plugin-bundle-css.html)
    > * [Supported languages](http://www.dita-ot.org/2.4/user-guide/DITA-globalization-languages.html) provides a common overview of languages supported
    >   for PDF and HTML-based output formats.
    > * [Third-party software](http://www.dita-ot.org/2.4/license/third-party-software.html) lists bundled software components with version 
    >   and license information for each library.

* DITA-OT 2.4.2 was released earlier today: 
  See <http://www.dita-ot.org/2.4/release-notes/>.

### New issues since last call

[6 new issues & pull requests](https://github.com/dita-ot/docs/issues?utf8=%E2%9C%93&q=created%3A2016-12-01..2017-01-05+sort%3Acreated-asc) were created since the last call.

- [ ] #[121][] – [Revise top-level documentation structure][121]
- [x] #[122][] – [Clarify CSS parameters][122]
- [x] #[123][] – [Refactor topic to three separate tasks][123]
- [x] #[124][] – [Move new "Third-party software" topic][124]
- [ ] #[125][] – [Add a Description of Dublin Core Outputs][125]
- [x] #[126][] – [Update saxon-gradle plugin version to 0.2.1][126]

### Fixed issues since last call

A total of [5 issues & pull requests](https://github.com/dita-ot/docs/issues?utf8=%E2%9C%93&q=closed%3A2016-12-01..2017-01-05+sort%3Acreated-asc) were closed.

- [x] #[118][] – [Add topics on customizing HTML output][118]
- [x] #[122][] – [Clarify CSS parameters][122]
- [x] #[123][] – [Refactor topic to three separate tasks][123]
- [x] #[124][] – [Move new "Third-party software" topic][124]
- [x] #[126][] – [Update saxon-gradle plugin version to 0.2.1][126]

Of those, [2 were pull requests](https://github.com/dita-ot/docs/issues?utf8=%E2%9C%93&q=merged%3A%3E%3D2016-12-01+) by Lionel Moi and Eero Helenius:

- [x] #[122][] – [Clarify CSS parameters][122]
- [x] #[126][] – [Update saxon-gradle plugin version to 0.2.1][126]


### Project planning board review 

The docs issue tracker at <https://github.com/dita-ot/docs/issues> currently lists 19 open issues, 68 closed (no open pull requests).

Our [GitHub Projects](https://github.com/dita-ot/docs/projects?sort=name) boards show the status of issues currently associated with each release milestone and serve as the primary planning overview for upcoming releases:

* [2.4.3 Release](https://github.com/dita-ot/docs/projects/4)
* [2.5 Release](https://github.com/dita-ot/docs/projects/3)

### Issue Discussion

#### [Add a Description of Dublin Core Outputs #125](https://github.com/dita-ot/docs/issues/125)

* Jarno mentions that the current mappings have never changed
* Suggests we might want to add a parameter that toggles that metadata generation on/off between formats, i.e. DC, schema.org and/or custom fields
* Not to be confused with accessibility attributes
* Primarily an SEO feature

#### [Update site search #35](https://github.com/dita-ot/dita-ot.github.io/issues/35)

There are several proposals to replace the search mechanism on the project website with something that would provide a better user experience:

1. **Algolia DocSearch**

    On December 1, 2016, Stephan suggested in the `#documentation` channel on Slack:

    > There is a free service called `docsearch` from a company called _Algolia_. You can use the service to get a small search box for searching the docs. Similar to what the DITA-OT docs does with DuckDuckGo, but more beautiful, because you don't have to leave the site. 

    > You can see an example on https://facebook.github.io/react/. 

2. **WebAssign custom search**

    Later in that discussion, Shane offered a custom solution he implemented for his employer, which considers DITA-specific criteria such as where terms appear title, shortdesc, index terms, etc.

    > Re docs search, I wrote a DITA-aware indexer and search for our helps a couple years ago; it's been working pretty well in our helps (see http://www.webassign.net/manual/instructor_guide).

    > Happy to talk with my company about contributing it […]. It has stemming and synonym support, and you can easily add synonyms and tweak the weighting of things like titles, indexterms, and short descriptions 

The plan is to test the Algolia DocSearch solution first, and if Shane is able to contribute his solution, we can evaluate that in a separate pull request.

#### [Revise top-level documentation structure #121](https://github.com/dita-ot/docs/issues/121)

Kris comments her approach as an IA would be informed by her tenure @ IBM, would usually begin by agreeing on a short list of top-level topics, assigning current topics to those.

Focus on task-based approach for most things, which can sometimes raise the issue of what to do with reference material, but with good related links, any potential negative effects of a separate top-level reference section can be mitigated, as users are directed from task-based material toward relevant reference content.

Peter raises the point that a multi-faceted approach should consider not only a single static hierarchy, but multiple entry points and ways of reaching information.

Jarno's would prefer that the _Parameter Reference_ should still be available on the top-level.

Shane suggests that people actually need reference material in the context of what they're trying to do _(how can I customize HTML5)_, so it may be better located there, rather than as a separate section.

Peter: why not do both?

Dawn echoes this idea: devise a publication structure that provides both dedicated reference sections _and_ includes relevant reference materials in the context of each user task.

How to move forward?

- [ ] Shane to prepare spreadsheet as the basis for a content inventory (per our [December call](https://github.com/dita-ot/docs/wiki/Meeting-minutes-2016-12-01))
- [ ] Kris to take a first pass at category suggestions

#### [Index the topics #53](https://github.com/dita-ot/docs/issues/53)

Peter has reviewed guidelines for indexing, wonders where to best summarize his findings. 

Roger points to the [project wiki](https://github.com/dita-ot/docs/wiki) as the central location for information on documentation process. 

- [ ] Peter to create wiki page for indexing resources
- [ ] Roger to enable index in dev PDF output

---

https://github.com/dita-ot/docs/wiki/Meeting-minutes-2017-01-05

---

[site-35]: https://github.com/dita-ot/dita-ot.github.io/issues/35
[118]: https://github.com/dita-ot/docs/issues/118
[121]: https://github.com/dita-ot/docs/issues/121
[122]: https://github.com/dita-ot/docs/issues/122
[123]: https://github.com/dita-ot/docs/issues/123
[124]: https://github.com/dita-ot/docs/issues/124
[125]: https://github.com/dita-ot/docs/issues/125
[126]: https://github.com/dita-ot/docs/issues/126
