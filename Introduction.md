Welcome to ALICE!  

[TOVE](https://github.com/zooniverse/tove) - backend for this project

This project was born out of the desire for researchers to edit transcriptions after they have seen a number of classifications and been retired by Panoptes. More detailed information can be gleaned from the [official docs](https://alice.zooniverse.org/about) on the site itself, which gives a rundown over all the ALICE features. There's also a good bit of developer and project info in the [Google Docs](https://drive.google.com/drive/u/1/folders/1scdkXRrWj_bxPAy6NEa12g1L8CTO_SSI).

Most importantly, to get started viewing and editing projects within ALICE, users should be given roles on Panoptes for projects they'd like to view. The three roles available in ALICE are: admin, editor, and viewer. You can view [this store file](https://github.com/zooniverse/text-editor/blob/d3e0912aa5b411c172eff166826d6cbf7d893884/src/store/ProjectsStore.js) to see what Panoptes roles match to corresponding roles in ALICE. 

For example, if I wanted to be an "Admin" in ALICE for Anti-Slavery Manuscripts, I would have to be marked as either an "owner" or "collaborator" in Panoptes for that project. If I do not have _any_ roles in Panoptes for Anti-Slavery Manuscripts, that project will not appear when I log in to ALICE.