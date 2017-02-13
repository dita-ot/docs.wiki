## DITA-OT Docs Call — February 02, 2017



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
* Roger
* Shane

### OT project status updates 

The DITA-OT contributor call was held immediately prior to the docs call.
Meeting minutes are available at <https://github.com/dita-ot/dita-ot/wiki/Meeting-minutes-2017-02-02>.

* DITA-OT 2.4.3 was released on January 29.
  See <http://www.dita-ot.org/2.4/release-notes/>.
  For docs changes, see <https://github.com/dita-ot/docs/compare/2.4.2...2.4.3>.

### New issues since last call

[1 new issue](https://github.com/dita-ot/docs/issues?utf8=%E2%9C%93&q=created%3A2017-01-05..2017-02-02+sort%3Acreated-asc) was created since the last call.

- [x] #[127][] – [args.logdir parameter is obsolete but still in docs][127]

The issue was resolved by adding a note to the [parameter description](http://www.dita-ot.org/dev/parameters/parameters-base.html#base__args.logdir):

> **Attention:** The args.logdir parameter is obsolete and will be removed in an upcoming version of DITA-OT. To write the log to a file, use `dita --logfile=file` or `ant -l file` to set the path to the log. Unless an absolute path is specified, the value will be interpreted relative to the current directory.

### Fixed issues since last call

A total of [4 issues](https://github.com/dita-ot/docs/issues?utf8=%E2%9C%93&q=closed%3A2017-01-05..2017-02-02+sort%3Acreated-asc) were closed _(no pull requests)_.

- [x] #[46][] – [Document additional configuration properties][46]
- [x] #[81][] – [Add topic on `local.properties` file][81]
- [x] #[102][] – [Necessary to Escape Backslashes in Properties][102]
- [x] #[127][] – [args.logdir parameter is obsolete but still in docs][127]

### Project planning board review 

The docs issue tracker at <https://github.com/dita-ot/docs/issues> currently lists 16 open issues, 72 closed.

Our [GitHub Projects](https://github.com/dita-ot/docs/projects?sort=name) boards show the status of issues currently associated with each release milestone and serve as the primary planning overview for upcoming releases:

* [2.4.4 Release](https://github.com/dita-ot/docs/projects/5)
* [2.5 Release](https://github.com/dita-ot/docs/projects/3)

### Discussion

Robert responded to a user who reported that the docs tutorial on [Bundling CSS in a custom HTML plug-in](http://www.dita-ot.org/dev/dev_ref/html-customization-plugin-bundle-css.html) is crashing: <https://github.com/dita-ot/dita-ot/issues/2583>.

Not clear at this point what the issue is, _should_ work as described, may be platform-specific (Windows) issue. Further testing required.

#### Specifying log files

Discussion of preferred method for specifying log files in builds arises around #[127][] and [dita-ot/dita-ot#2579][2579]. 

Shane points out that it would be helpful if DITA-OT provided a parameter that would allow a different log file to be set for each target. Kris agrees that passing an argument to the CLI once doesn't cut it, we need a real parameter.

Shane created a new issue [dita-ot/dita-ot#2587][2587]:

> Building multiple targets and creating a log file for each target is a common workflow. A log filename can be specified on the command line for Ant or dita-command based builds, but this does not address the problem for a single build with multiple targets, and adds complexity to build scripts that run multiple builds.

> Proposing that we create a new `args.logfile` parameter for builds that can be set either by the current `--logfile` command argument or in a properties file. 

— _4 minutes later, the issue was closed as `won't fix`_.

#### Indexing

Kris reports that Peter sent her a message saying that he can't join today's call, but hopes to help from mid-February.

Kris suggests we should plan to focus on indexing or top-level structure for the next docs call.

Indexing work is less visible, might be better suited to an iterative process than top-level reorg, which will be immediately apparent (and thus perhaps best isolated on a separate branch).

(Need to keep release milestones in mind, targeting May release and November.)

- [x] Shane will prepare a spreadsheet with current topics to use as an indexing worksheet:  
    https://docs.google.com/spreadsheets/d/1SyvjMTIIOu7ICoA16FwX758QnvmWF3nN2K0XP5VNvaw/

Kris hopes to find the time to begin reviewing & contributing to the spreadsheet.

##### Taxonomy Tools

The UK Government Digital Service recently published an article on [Using data science to build a taxonomy for GOV.UK](https://gdsdata.blog.gov.uk/2017/01/12/using-data-science-to-build-a-taxonomy-for-gov-uk/), which provides insight into how they approach the task of taxonomy creation for a large body of content.

They have open-sourced the tools they use, and we might be able to adapt their approach for gathering a list of potential index terms for the DITA-OT docs: <https://github.com/alphagov/govuk-lda-tagger>.


#### Reorg

Top-level customization node currently contains subsections for PDF & HTML, but some topics in PDF section actually apply to _all_ types of customization. Split these out into a section on customizations in general, leaving only specifics in PDF & HTML sections.

---

https://github.com/dita-ot/docs/wiki/Meeting-minutes-2017-02-02

---

[46]: https://github.com/dita-ot/docs/issues/46
[81]: https://github.com/dita-ot/docs/issues/81
[102]: https://github.com/dita-ot/docs/issues/102
[127]: https://github.com/dita-ot/docs/issues/127
[2579]: https://github.com/dita-ot/dita-ot/issues/2579
[2587]: https://github.com/dita-ot/dita-ot/issues/2587

Created 2017-02-02 15:44 
