Hereby lies the brief roadmap for the Diablo III analyzer project.

For now, I will only mention short goals, without a rigid structure for them. But, as the project progresses - the structure would be added as well as the markup for the finished goals.

The current state for the roadmap consists of the following stages:
* Create a thread controller class to start and monitor background processes (basically - work with db or with web requests)
* Create structure classes for the following blizzard Json types: Era\Season index, Era\Season ladder types, Era\Season ladder data (ladder row + player)
* Make Json parses methods for the new incoming Json types
* Assign the work with new methods (+token requests) to thread controller class
* Add to UI the current token registration info and the background processes log as a richtext container.
