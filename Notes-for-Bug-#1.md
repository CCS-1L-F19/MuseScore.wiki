Looking for where code that moves cursor while in play mode.

The only line of code that seems to do anything cursor related when a "play" event is recieved is seq->start() in ScoreView::changeState.

MuseScore::setPos is probably called where play loop is.

There's a function called heartbeatTimeout that looks promising. A heartbeak in computer science is a signal that a device or process is functioning normally. Maybe the GUI thread is supposed to be emitting a heartbeat, but doesn't, and QT calls this function regularly as a result. Could be a hacky way of having the process thread interact with the gui thread.

There is a process thread, which seems to be where most of the code is run, and there's a gui thread (I'm thinking this is what I need to find)

Current questions:
What is a utick vs tick?
