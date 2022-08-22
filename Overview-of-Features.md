# Overview of Features - User View

Hi, welcome! If you're reading this page, you're probably wondering exactly how ALICE functions from a **user's perspective.** Here's a guide of what its features are, so you know how things _should_ work. (Mostly so, if you're a dev, you can tell if something's gone _wrong_ and figure out a fix).

In summary:
- ALICE is meant to for "editors" who want _review transcriptions_ submitted by Zooniverse volunteers.
  - So this app's use comes _after_ a typical Zooniverse "transcription project" has _finished,_ or at least has _some_ user-submitted data to work with.
- ALICE's major features can be divided into its respective _pages._
- ALICE requires a few external dependencies to work properly:
  - [Panoptes](https://github.com/zooniverse/panoptes) for authentication and for Subject data
  - [TOVE](https://github.com/zooniverse/tove), which provides an index of projects/workflows owned by the user, and keeps track of the edited/reviewed state of each Subject.
  - [Caesar](https://github.com/zooniverse/caesar) for aggregation data for each Subject (i.e. the transcriptions from volunteers, which the editor then reviews)
- ALICE requires you to have a very specific user and project setup to make any sense.

## Standard User and Project Setup

⚠️ ALICE will **not make sense** to a general Zooniverse user, and in fact, most users would not be able to access any of ALICE's features. This app is _very specifically_ designed for an audience of "transcription project editors".

The Zooniverse project must be set up as follows:
- The project must have a transcription-type workflow.
- The project must be registered on TOVE. _(❗ I have no idea how to do this, and this should be documented. @shaun.a.noordin)_
- The project's transcription workflow(s) must have an "aggregation data" setup on Caesar. _(❗ I have a vague idea how to do this, and this should be documented too. @shaun.a.noordin)_

The Zooniverse user must be set up as follows:
- The user must be a **collaborator** on the project.

For example, on _staging,_ we have the following test user + test project set up:
- User `zootester1` is a collaborator on "Anti-Slavery Testing" (originally a test project for [Anti-Slavery Manuscripts](https://github.com/zooniverse/anti-slavery-manuscripts))
- The "Anti-Slavery Testing" project (ID [1764](https://master.pfe-preview.zooniverse.org/lab/1764/?env=staging), slug `wgranger-test/anti-slavery-testing`) is registered on TOVE staging and has several Workflows, Groups (Subject Sets), and Subjects already indexed. 

(last checked 2022.08.22)

As a developer, you can either use the zootester1 user account to test the following features, or add yourself as a collaborator to `wgranger-test/anti-slavery-testing`.

## Features (Pages)

As mentioned, ALICE's functionality and features are organised by pages. The following examples uses `local.zooniverse.org` and the Anti-Slavery Testing project, because the assumption is that, if you're reading this far, you're probably a dev trying to run a debug on localhost. Good luck!

### Home Page

Path: (root)
URL: https://local.zooniverse.org:3000/

### About Page

Path: `/about`
URL: https://local.zooniverse.org:3000/about

### Projects Page

path: `/projects`
URL: https://local.zooniverse.org:3000/projects

### Workflows Page

Path: `/projects/{PROJECT_ID}/workflows`
Example URL: https://local.zooniverse.org:3000/projects/1764/workflows

### Groups Page

Path: `/projects/{PROJECT_ID}/workflows/{WORKFLOW_ID}/groups`
Example URL: https://local.zooniverse.org:3000/projects/1764/workflows/3085/groups

### Subjects Page

Path: `/projects/{PROJECT_ID}/workflows/{WORKFLOW_ID}/groups/{GROUP_ID}/subjects`
Example URL: https://local.zooniverse.org:3000/projects/1764/workflows/3085/groups/12345/subjects

### Subject (Edit) Page

Path: `/projects/{PROJECT_ID}/workflows/{WORKFLOW_ID}/groups/{GROUP_ID}/subjects/{SUBJECT_ID}/edit`
Example URL: https://local.zooniverse.org:3000/projects/1764/workflows/3085/groups/12345/subjects/85070/edit