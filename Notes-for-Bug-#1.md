Looking for where code that moves cursor while in play mode.

The only line of code that seems to do anything cursor related when a "play" event is recieved is seq->start() in ScoreView::changeState.

MuseScore::setPos is probably called where play mode is.

There is a process thread, which seems to be where most of the code is run, and there's a gui thread (I'm thinking this is what I need to find)

Current questions:
What is a utick vs tick?
