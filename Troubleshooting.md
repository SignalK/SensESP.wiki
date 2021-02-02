A not-at-all-organized assortment of common problems and solutions.

### Missing Libraries

You're trying to build a SensESP project, and you get an error about a particular library not being found, or not installed, or something like that. Likely problems are `ESP Async WebServer`, `ESPTrueRandom`, and `RemoteDebug` (but on the future, it could be others).

Try installing `git` on your computer: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

The libraries listed above can be installed only from their git repo url, and without `git`, that won't work.

### Problems Connecting To, or Staying Connected To, Your Network, or Your SK Server

If the Signal K Server on your computer was installed by some other program, like OpenPlotter, it may have made some settings about network sharing, or some other settings, that just don't seem to work well with SensESP. (Someone posted the solution to this on Slack, but I can't find it - when I do, I'll update this - but for now, focus on "network sharing" settings - I think that's the real issue.)