# TVML Customizations

"Out of the box", TVML does not come with any real behavior.  A user can change the highlighted item, press "select", press "play", and go to the previous document on the navigation stack, but without event handling, you can't even navigate from one page to another.

Since we're not downloading any JavaScript from sources outside of the app, we've had to customize TVML a little bit to make this work.  So far, we've mostly managed to just add custom attributes to existing elements.

## Supported in 1.0

* If a selectable element has an "href" attribute that points to another TVML page, selecting that element will navigate to that page, putting the new page on the document stack.

* If a selectable element has a "navtype" attribute, then selecting it does something else.

  * With navtype="video", the href is interpreted as a video to play full screen.  We do not support queueing multiple items at this time, nor do we support audio.  (You can however play back audio by creating a page that includes that audio in its background.)

  * With navtype="back", the top document is popped off the stack.  This is better than just linking to the previous page because it keeps the navigation stack from growing uncontrollably.

  * With navtype="top", everything except the first document is popped off the stack.  This is a way to provide a "start over" button.

  * With navtype="go", we look for an element with id="addressbar" on the same page, and query its keyboard for text.  What's that mean?  Put a text input and a "go" button on the same page, and you can enter a TVML URL into the text input and press the "go" button, and you'll go to that page.

  * Using navtype="replace" is just like using an href without a navtype, except the new document *replaces* the current document on the navigation stack, instead of pushing a new location on to the stack, so the "back" behavior will be different.

* If the document's first child element (whichever template element you're using) has "delay" and "href" attributes, then after "delay" seconds, the content will be replaced by the page at "href", unless another page is shown before then.  This provides a way to automatically rotate the displayed content over time (which for example is useful for kiosks or e-signage applications, and can provide a way for interfaces to "time out" after a period of inactivity).

* The custom element "html" provides **extremely** lightweight support for rendering very simple HTML.  An "html" element with a "src" attribute will convert the HTML at that URL to a styled text string and then attempt to display that string.  There's no dynamic behavior, no support for linking, and no support for images.  But if you've got something like a simple privacy policy or "README" written in HTML, you can at least display it without converting it.  If you want to include the HTML within the TVML document so there's no additional network request to fetch it, for now you can do that by using a "data:" URL.  (I'm still investigating some other mechanisms.)

## Supported in 1.1

* The custom element "timestamp" will crudely display the time that the page is rendered.  You can provide a "format" attribute, set to a date format as per Unicode Technical Standard #35.

* A navtype of "open" will ask the *system* to open the URL in the "href" attribute.  This is mostly interesting if you know the custom URL scheme for another app.  You can build a page that directs other apps to do things.

Examples for most of these can be seen in [the "tvml" folder of the project](https://github.com/dfjdejulio/TVML-Viewer/tree/master/TVML%20Viewer/tvml), which is included directly inside the application download.

That's it for now.  What else do we need for this to be useful?