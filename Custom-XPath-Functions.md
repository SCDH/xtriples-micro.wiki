# Custom XPath Function

With `xtriples-micro`, we are not limited to the [standard XPath
functions](https://www.saxonica.com/documentation12/index.html#!functions/fn),
but can write and use our function library.

## Writing a Function Library

`xtriples-micro` evaluates the XPath expressions in an XTriples
configuration with `<xsl:evaluate>`. For making a custom function
known to the processor when evaluating an XPath expression from
`<xsl:evaluate>`, it has to be declared visible; cf. the [XSLT 3.0
Specs](https://www.w3.org/TR/xslt-30/#evaluate-static-context):

> Function signatures:
>    [...]
>    All user-defined functions present in the containing package provided their visibility is not hidden or private;

E.g., the `utils:diwan-code#1` function from the following xsl
stylesheet is declared visible (`visibility="public"`) und thus can be
used in an XTriples configuration.

```xsl
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
    xmlns:xs="http://www.w3.org/2001/XMLSchema"
    xmlns:map="http://www.w3.org/2005/xpath-functions/map"
    xmlns:utils="https://edition-ibn-nubatah.arabistik.uni-muenster.de/textapi/utils/"
    xpath-default-namespace="http://www.tei-c.org/ns/1.0" exclude-result-prefixes="#all"
    version="3.0">

    <xsl:param name="extract-recension-location"
        select="resolve-uri('../target/dependencies/seed-tei-transformations/xsl/projects/alea/tei/extract-recension.xsl', static-base-uri())"/>

    <xsl:param name="diwan-code-re" as="xs:string"
        select="'^([A-Z]*)([a-z]+)([1-9][0-9]*)([a-z]*)$'"/>

    <xsl:param name="project-slug" as="xs:string" select="'edition-ibn-nubatah'"/>

    <!-- make a work identifier for diwan from a given listWit element -->
    <xsl:function name="utils:diwan-code" as="xs:string" visibility="public">
        <xsl:param name="listWit" as="element(listWit)"/>
        <xsl:choose>
            <xsl:when test="$listWit/@xml:id">
                <xsl:value-of
                    select="$listWit/@xml:id => replace('[a-z]', '') || $listWit/ancestor::TEI/@xml:id => lower-case()"
                />
            </xsl:when>
            <xsl:otherwise>
                <xsl:value-of select="$listWit/ancestor::TEI/@xml:id"/>
            </xsl:otherwise>
        </xsl:choose>
    </xsl:function>

	<!-- other custom functions -->

</xsl:stylesheet>
```

## Using a Function Library

Of cource, the function library has to be loaded into the XSLT
processor. This can be achieved by not using `xtriples-micro`
stylesheet directly, but indirectly via a stylesheet that loads it and
the new function library:


```xsl
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
    xmlns:xs="http://www.w3.org/2001/XMLSchema" exclude-result-prefixes="xs" version="3.0"
    default-mode="eval-xtriples">

    <xsl:import href="../target/dependencies/xtriples/xsl/extract-collection.xsl"/>

    <xsl:import href="my-function-library.xsl"/>

</xsl:stylesheet>
```

