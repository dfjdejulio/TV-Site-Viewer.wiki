It turns out that the TVML rendering system itself ignores XML stylesheet directives.  So, if the first two lines of your TVML file are...

    <?xml version="1.0" encoding="UTF-8"?>
    <?xml-stylesheet href="tvml.xsl" type="text/xsl"?>

...and if "tvml.xsl" is an XSL style sheet that turns your TVML into reasonable XHTML, then a lot of ordinary web browsers will display the TVML file in at least a basically useful manner.

The downside is that if your server produces XML and you wanted to use XSLT to transform it into both XHTML and TVML, you'll need to do that server-side for now.

(Note: I'm still coming up with reasonable XSL style sheets for this, which I'll share once I have.  I've been focused in other areas.)