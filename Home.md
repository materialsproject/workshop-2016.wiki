Welcome to the workshop-2016 wiki!

*Tutorial developers*: All tutorials will assume participants have an open Jupyter Notebook server. A Jupyterhub will be set up for those who cannot / choose not to set up a personal server on their laptops. Thus, you can assume all users have access to an isolated filesystem with Linux terminal (via the Jupyter interface) and Notebooks using Python 2 or 3 kernels with Python packages (pymatgen, fireworks, etc.) and MongoDB pre-installed. Indicate in your tutorial's wiki page any dependencies so we can ensure our served Docker images have them pre-installed.

*Tutorial structure*: Each (1hr 15min) tutorial should be made up of "episodes" that are 10-30 minutes long, *including* 5-10 minutes for one or more exercises.<sup>[1](#swc-lesson-design)</sup> 

# Agenda

&dagger; Primary instructor / content developer <br>
&Dagger; Secondary instructor / content developer

The "primary" instructor is responsible for the section, and the "secondary" person is responsible to the primary, i.e. so the primary doesn't feel overwhelmed and can expect to be able to reach out to someone specific for help if desired.

## Thu morning
- 09:00-09:15 [Intro](S0 Intro)
  - **Kristin**&dagger; gives welcome, overview of MP and of agenda for next two days
- 09:15-10:30 [Web site](S1 Web site)
  - **Donny**&dagger;, **Miao**&Dagger; walk through selection of apps and material detail pages
  - exercises: ...
  - **Ying-Yu** invites people to sign up for her [usability research study](Usability Research Study)
- 10:30-10:45 coffee break
- 10:45-12:00 [API use](S2 API use)
  - **Donny**&dagger;, **Patrick**&Dagger; intro MPRester methods, query() syntax, mapidoc repo
  - exercises: ...
- 12:00-13:00 lunch

## Thu afternoon
- 13:00-13:15 catch-up/debugging
- 13:15-14:30 [Pymatgen core use](S3 Pymatgen core use)
  - **Joey**&dagger;, **Murat**&Dagger; go over useful pmg functionality with example structures
  - exercises: ...
- 14:30-14:45 coffee
- 14:45-16:00 [A manual workflow](S4 A Manual workflow)
  - **Shyam**&dagger;, **Joey**&Dagger; walk through a manual workflow.
  - exercises: ...

## Fri morning
- 09:00-09:15 intro
- 09:15-10:30 [Automating workflows (Fireworks)](S5 FireWorks)
  - **Murat**&dagger;, **Shyam**&Dagger; automate previous manual workflow(s) with FireWorks
  - exercises: ... (monitoring, debugging)
- 10:30-10:45 coffee break
- 10:45-12:00 [Reusing workflows (MatMethods)](S6 MatMethods)
  - **Kiran**&dagger;, **Murat**&Dagger; introduce a framework for composing/reusing workflows
  - exercises: ...
- 12:00-13:00 lunch

## Fri afternoon
- 13:00-13:15 catch-up/debugging
- 13:15-14:30 [Querying your data (MongoDB)](S7 MongoDB)
  - **Shyue**&dagger;, **Donny**&Dagger; review mongo syntax and interfaces (pymongo, pymatgen-db, flamyngo)
  - exercises: ...
- 14:30-14:45 coffee
- 14:45-16:00 [Contributing data to MP](S4 Contributing)
  - **Patrick**&dagger;, **Donny**&Dagger; introduce MPContribs
  - exercises: ...

# References
<a name="swc-lesson-design">1</a>: Software Carpentry lesson [organization](http://swcarpentry.github.io/lesson-example/03-organization/), [design](http://swcarpentry.github.io/lesson-example/01-design/).