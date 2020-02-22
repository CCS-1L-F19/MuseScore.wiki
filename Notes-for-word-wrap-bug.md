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

`TBox` has a member `Text*` that is initialized to a `new Text` and never modified. So basically the text is just a normal member.

`TextBase::drawEditMode` draws some stuff. Maybe look for other draw functions?