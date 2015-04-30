Short term plan:
* Add a worker process running alongside the node server
* At the beginning of the day, or when it starts, it randomly chooses a time during the day in which to tweet and chooses one of the upcoming events.  when the time comes, tweet it.
* Also use this new worker process to send emails instead of blocking on the main thread

Open questions:
* Should we run a clock process which communicates with one or more worker processes or just have a clock process which also does running?  Answer: A clock and a worker, because that's better for mail sending too.
* Should we tweet events when they're approved?  Admins tend to approve them in a batch so this will just flood twitter, maybe unpleasantly.

Long term plan: (architecture astronauting)
* Each day has three slots, morning/afternoon/evening, which are posted pseudo-randomly throughout the day
* These are populated ahead of time and can be edited by admins
* Perhaps add hashtags to events when they're added for inclusion?
