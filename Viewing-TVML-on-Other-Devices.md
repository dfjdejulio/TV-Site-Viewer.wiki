It turns out that the TVML rendering system itself ignores XML stylesheet directives.  So, if the first two lines of your TVML file are...

    <?xml version="1.0" encoding="UTF-8"?>
    <?xml-stylesheet href="tvml.xsl" type="text/xsl"?>