Initially, the code was developed and hosted on launchpad.  At the time, launchpad had a lot of supporting resources that were attractive including ticket management and wiki support.  In addition, there was the possibility of using the packaging system to push out updates to users.

With Canonical's announcement that Launchpad was going to start supporting GitHub, and given that our other projects are also available on GitHub, we decided to move Scargo to Github.

We think that this gives us the same distributed version control benefits, but with the added support from our continuous integration system.

Part of this project was looking at building a continuous integration system, and this relies heavily on integration with our source repository provider.