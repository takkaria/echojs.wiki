Introduce two new processes, `clock` and `worker`.  Use these to control interactions between Echo and the outside world.

## `worker`

This process connects to a [beanstalkd](http://kr.github.io/beanstalkd/) server for its task-queue.  It has one command, 'tweet', which takes a given event and tweets it using the Twitter API.  Perhaps we should use an URL-shortening service like [the bitly API](http://dev.bitly.com/links.html#v3_shorten) to make more room for tweets.

### Future plans

We can use this to send emails off the main thread, too.

## `clock`

This process uses [node-cron](https://github.com/ncb000gt/node-cron) to choose an event to tweet once a day.  This event is selected semi-randomly: it should be coming up in the near future, but it needn't be the next event.  Then this event is queued for the worker to run at a randomly-chosen time during the day.

### Future plans

It would be nice to evolve this into something more sophisticated, where tweets are editable by admins rather than being completely automatic.  Sometimes there's more than one event coming up on a day, so it would be good to work out how to tweet all of these without being spammy, perhaps using max 3 slots per day (morning, afternoon, evening).

Also, this could be used to post to Facebook an 'upcoming events' list every Monday morning (or Sunday afternoon).