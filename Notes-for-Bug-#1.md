Looking for where code that moves cursor while in play mode.

The only line of code that seems to do anything cursor related when a "play" event is recieved is seq->start() in ScoreView::changeState.

MuseScore::setPos is probably called where play loop is.

There is a process thread, a gui thread, and a real-time thread (I'm thinking this is what I need to find).

There's a function called heartbeatTimeout that looks promising. A heartbeak in computer science is a signal that a device or process is functioning normally. Maybe the GUI thread is supposed to be emitting a heartbeat, but doesn't, and QT calls this function regularly as a result. Could be a hacky way of having the process thread interact with the gui thread.

Seq has two iterators, playPos and guiPos, which are called in the real-time and gui threads respectively.

audio driver _driver in Seq is started with startTransport and stopped with stopTransport. Also runs on its own thread. Could be another lead.

Seq::process is called by a PortAudio callback. Maybe this is the magic function?

TempoMap inherits from std::map<int, TEvent>. I think the keys are ticks and the events are tempo change events.

There is a toGui signal in Seq. Maybe you can use this to find the gui thread?
Ok nope the gui thread is just the main thread.

### Answered questions:
**What is a utick vs tick?**

utick means unrolled tick (like after taking repeats and stuff into account). Same for utime.

**What is the gui thread?**

The main thread. It is what is started by qapp->exex()

