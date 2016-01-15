"Out of the box", TVML does not come with any real behavior.  A user can change the highlighted item, press "select", press "play", and go to the previous document on the navigation stack, but without event handling, you can't even navigate from one page to another.

Since we're not downloading any JavaScript from sources outside of the app, we've had to customize TVML a little bit to make this work.  So far, we've managed to just add custom attributes to existing elements.

* If a selectable element has an "href" attribute that points to another TVML page, selecting that element will navigate to that page, putting the new page on the document stack.

* If a selectable element has a "navtype" attribute, then selecting it does something else.

  * With navtype="video", the href is interpreted as a video to play full screen.

  * With navtype="back", the top document is popped off the stack.  This is better than just linking to the previous page because it keeps the navigation stack from growing uncontrollably.

  * With navtype="top", everything except the first document is popped off the stack.  This is a way to provide a "start over" button.

  * With navtype="go", we look for an element with id="addressbar" on the same page, and query its keyboard for text.  What's that mean?  Put a text input and a "go" button on the same page, and you can enter a TVML URL into the text input and press the "go" button, and you'll go to that page.

That's it for now.  What else do we need for this to be useful?