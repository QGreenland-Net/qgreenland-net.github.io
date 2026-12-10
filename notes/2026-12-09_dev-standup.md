---
title: "2026-12-09: Dev standup"
date: "2026-12-09"
---

## Participants

* Robyn M
* Jeanette
* Trey


## Discussion

* Chat about hackathon/workshop that we wont be doing it because we will use developer time on OGDC instead.
* Discussion regarding rushiraj's work on multi-step templates. Didn't get fully to the execution phase but laid ground work. Things to work out there.
* Trey
    * extending database to track recipe execution. PR is nearly ready for review
    * parent argo workflow that spins off child workflows would be ideal
    * does argo through hera natively support multi-step? YES but issue is combining multiple workfows. couldnt do shell and then VIZ within argo. could do a wait time between with triggers

* Robyn
    * Working on #70/#71/#27 which are all very related they are all in progress on the board with some new comments. Branch open but still working through the coding there.

* Jeanette
    * will be able to do maintenance after allocation is over.
    * finishing up viz raster work where you can tile, formalizing into viz raster and viz workflow
    * need to make some changes to ogdc-runner docker image for the PVC mount. Owner is root now. Need to update to better practice so that it's running with a particular user ID.
