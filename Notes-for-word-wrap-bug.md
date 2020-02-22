insert text frame command is called at scoreview.cpp::2312.

A text frame is a `class TBox`, defined in textframe.cpp

Also probably relevant: `class Text`, defined in text.cpp. Uses `QXmlStreamReader`.

`ScoreView::startEdit` also relevant.


^^ all of that is storage of text after it has been edited and the user pressed `esc`. Now I need to find how it's displayed in the editor (and also how it's drawn after it's been edited).

Maybe use UI to find what code is used for user editing? Text inspector used to change text properties?

`mscore/inspector/inspector_stafftext`

redrawing UI is done in `MuseScore::endCmd`

`TextBlock::insert` is indirectly called by `TextBase::edit`

`TextBase` has an array of `TextBlocks`, each of which is a row in `TextBase`. Each `TextBase` has an array of `TextFragment`s.

Figure out relationship betweeen `TextBase` and `TBox`. I think `TBox` is the permanent thing on the staff, while `TextBase` is the temporary thing that's used to edit the contents of `TBox`