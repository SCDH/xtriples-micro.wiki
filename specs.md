<div data-xmlns="http://www.w3.org/1999/xhtml" data-template="templates:surround" data-template-with="templates/page.html" data-template-at="content">
<div class="row-fluid">
<div class="span16">
<section id="generated-page" class="page-header" data-template="config:app-title">
<h1 data-template="config:app-title">Generated page</h1>
<p>A generic webservice to extract RDF statements from XML
resources.</p>
</section>
<div class="row-fluid">
<section id="documentation" class="span8">
<h2>Documentation</h2>
<h3 id="background">Background</h3>
<p>The extraction of RDF statements from XML data can be a complicated
process involving a lot of XSLT magic. Transformations are always
specific to the XML data in question and cannot easily be applied to
other XML repositories. It gets even more difficult if the markup of the
XML data in question cannot be influenced.</p>
<p>However, the underlying principle of creating RDF statments out of
XML data is simple.</p>
<ul>
<li>If we take a XML resource or a value in it as the thing we want to
talk about, this is our <strong>subject</strong>.</li>
<li>We want to join this subject to &quot;something else&quot; using a
<strong>predicate</strong> from a controlled vocabulary.</li>
<li>This &quot;something else&quot; is our <strong>object</strong>, consisting
either of the XML resource itself, some value in it or some other
resource on the semantic web.</li>
</ul>
<p>The XTriples webservice makes it possible to create such statements
out of any XML data based on a simple XML configuration. The
configuration defines the XML resources to crawl, the vocabularies to
use and a number of <strong>XPATH/XQuery based statement
patterns</strong> to apply on the data.</p>
<p>The webservice accepts POST or GET request to
<code>https://xtriples.lod.academy/extract.xql</code>.</p>
<h3 id="Request">Requests</h3>
<h4 id="post-requests">POST requests</h4>
<p>You can submit POST requests to
<code>https://xtriples.lod.academy/extract.xql</code></p>
<p>The request body should contain your XTriples configuration.
Additionally, you need to send the <code>Content-Type</code> HTTP header
with a value of <code>application/xml</code> and the <code>format</code>
HTTP header with one of the following values:</p>
<h6 id="reference">Reference</h6>
<table class="table table-bordered">
<thead>
<tr class="header">
<th>value</th>
<th>result</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>rdf</td>
<td>returns extraction result as RDF</td>
</tr>
<tr class="even">
<td>turtle</td>
<td>returns extraction result in Turtle notation</td>
</tr>
<tr class="odd">
<td>ntriples</td>
<td>returns extraction result as N-Triples</td>
</tr>
<tr class="even">
<td>nquads</td>
<td>returns extraction result as N-Quads</td>
</tr>
<tr class="odd">
<td>trix</td>
<td>returns extraction result as TriX named graph</td>
</tr>
<tr class="even">
<td>json</td>
<td>returns extraction result as JSON-LD</td>
</tr>
<tr class="odd">
<td>svg</td>
<td>returns extraction result as SVG Graph</td>
</tr>
<tr class="even">
<td>xtriples</td>
<td>returns extraction result as XTriples XML for extractging
purposes</td>
</tr>
</tbody>
</table>
<p>If you send no format header, the format defaults to rdf.</p>
<h4 id="get-requests">GET requests</h4>
<p>The most compact way to use the webservice is via HTTP GET requests.
This is the URL scheme:</p>
<p><code>https://xtriples.lod.academy/extract.xql?configuration=###YOUR_URI###&amp;format=###FORMAT_KEYWORD###</code></p>
<p>The keywords for the format parameter are the same as for direct POST
requests (see above).</p>
<h3 id="basic-configuration">Basic configuration</h3>
<p>A configuration consists of a simple XML structure that tells the
webservice which XML collections to crawl and which statements to
extract from each resource of a collection. It has three relevant
areas.</p>
<h6 id="code">Code</h6>
<pre class="prettyprint linenums"><code>&lt;xtriples&gt;
    &lt;configuration&gt;
        &lt;vocabularies&gt;
            [1]
        &lt;/vocabularies&gt;
        &lt;triples&gt;
            &lt;statement&gt;[...]&lt;/statement&gt;
            &lt;statement&gt;[...]&lt;/statement&gt;
            &lt;statement&gt;[...]&lt;/statement&gt;
            [2]
        &lt;/triples&gt;
    &lt;/configuration&gt;
    &lt;collection&gt;
        [3]
    &lt;/collection&gt;
&lt;/xtriples&gt;</code></pre>
<p>Below <code>&lt;collection&gt;</code> you configure the XML data that
should be processed by the service. Below
<code>&lt;vocabularies&gt;</code> you can configure the RDF vocabularies
you would like to use. Below <code>&lt;triples&gt;</code> you configure
one ore more <code>&lt;statement&gt;</code> patterns that contain your
<em>subjects</em>, <em>predicates</em> and <em>objects</em>.</p>
<h4 id="collection">The &lt;collection&gt; tag</h4>
<p>A collection consists of XML data. It can be a single XML file with
repeating nodes that represent the &quot;resources&quot;. It can also be a XML
based list of URLs pointing to single XML resources. During extraction
the webservice crawls over all resources of a collection and applies the
configured statements patterns to each XML resource. It is possible to
use several <code>&lt;collection&gt;</code> tags per configuration.</p>
<h6 id="reference-1">Reference</h6>
<table class="table table-bordered">
<thead>
<tr class="header">
<th>attributes</th>
<th>required</th>
<th>values</th>
<th>description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>uri</td>
<td>no</td>
<td>string</td>
<td>The XML of the collection will be fetched from this URI if it is not
submitted literally to the webservice.</td>
</tr>
<tr class="even">
<td>max</td>
<td>no</td>
<td>integer</td>
<td>When set the extraction will stop after the number of resources set
in this attribute.</td>
</tr>
</tbody>
</table>
<p>There are three methods for crawling the resources of a collection:
XPATH based, link based and literal.</p>
<p><strong>Note:</strong> It is possible to mix the three methods within
a <code>&lt;collection&gt;</code> tag.</p>
<h5 id="xpath-based-resource-crawling">XPATH based resource
crawling</h5>
<p>XPATH based resource crawling is an automatic way of extracting XML
resources. It is very handy if you want to crawl a collection with an
unkown number of resources. The XPATH constructs the path to the XML
resources of a collection. You specify it with curly braces in the
<code>uri</code> attribute of a child <code>&lt;resource&gt;</code> of
your <code>&lt;collection&gt;</code> tag.</p>
<h6 id="code-1">Code</h6>
<pre class="prettyprint linenums"><code>&lt;xtriples&gt;
    &lt;configuration&gt;
    [...]
    &lt;/configuration&gt;
    &lt;collection uri=&quot;http://xml.collection.somewhere/resources.xml&quot;&gt;
        &lt;resource uri=&quot;http://xml.collection.somewhere/resources/{//id}.xml&quot; /&gt;
    &lt;/collection&gt;
&lt;/xtriples&gt;</code></pre>
<p>In this example, the <code>uri</code> attribute of the
<code>&lt;collection&gt;</code> tag points to a XML file that contains a
list of IDs of XML resources to harvest. During extraction, this list
provides the context for the expression in the <code>uri</code>
attribute of the child <code>&lt;resource&gt;</code> tag. The attribute
of the <code>&lt;resource&gt;</code> tag contains a URL. At any position
within the URL string you are allowed to use XPATH expressions in curly
braces that will be executed on the XML of the
<code>&lt;collection&gt;</code>. In the above example, the service will
walk through all ids found by the XPATH expression in the
<code>&lt;collection&gt;</code> and substitute the curly brackets,
building correct links to XML resources.</p>
<h6 id="example-1-xpath-based-resource-crawling-with-resources-all-in-one-single-file">Example
1: XPATH based resource crawling with resources all in one single
file</h6>
<p><span data-template="app:link" data-template-href="$baseUrl/examples/gods/all.xml" data-template-class="btn btn-info btn-mini">XML</span> <span data-template="app:link" data-template-href="$baseUrl/examples/gods/conf-01.xml" data-template-class="btn btn-info btn-mini">Configuration</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-01.xml" data-template-class="btn btn-info btn-mini">Result</span></p>
<h6 id="example-2-xpath-based-resource-crawling-with-resources-spread-over-multiple-files">Example
2: XPATH based resource crawling with resources spread over multiple
files</h6>
<p><span data-template="app:link" data-template-href="$baseUrl/examples/gods/index.xml" data-template-class="btn btn-info btn-mini">XML</span> <span data-template="app:link" data-template-href="$baseUrl/examples/gods/conf-02.xml" data-template-class="btn btn-info btn-mini">Configuration</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-02.xml" data-template-class="btn btn-info btn-mini">Result</span></p>
<h5 id="link-based-resource-crawling">Link based resource crawling</h5>
<p>Link based resource crawling works by submitting
<code>&lt;resource&gt;</code> tags below the
<code>&lt;collection&gt;</code> tag with complete URLs to the XML
files.. This approach is handy if you know all URLs of a collection in
advance or if you want to crawl a fixed number of resources. Just add
any number of resource tags below the <code>&lt;collection&gt;</code>
tag with the link to the according resource in the <code>uri</code>
attribute. Here is an example:</p>
<h6 id="code-2">Code</h6>
<pre class="prettyprint linenums"><code>&lt;xtriples&gt;
    &lt;configuration&gt;
    [...]
    &lt;/configuration&gt;
    &lt;collection&gt;
        &lt;resource uri=&quot;http://xml.collection.somewhere/resources/1.xml&quot; /&gt;
        &lt;resource uri=&quot;http://xml.collection.somewhere/resources/2.xml&quot; /&gt;
        &lt;resource uri=&quot;http://xml.collection.somewhere/resources/3.xml&quot; /&gt;
    &lt;/collection&gt;
&lt;/xtriples&gt;</code></pre>
<p>This will make the webservice crawl the three resources in
question.</p>
<h6 id="example-3-link-based-resource-crawling-with-fixed-resources-in-the-configuration-file">Example
3: Link based resource crawling with fixed resources in the
configuration file</h6>
<p><span data-template="app:link" data-template-href="$baseUrl/examples/gods/conf-03.xml" data-template-class="btn btn-info btn-mini">Configuration</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-03.xml" data-template-class="btn btn-info btn-mini">Result</span></p>
<h5 id="literal-resource-crawling">Literal resource crawling</h5>
<p>Crawling of literal XML resources is the fastest way of extracting
statements. In this approach the XML resources are submitted literally
to the webservice. Just submit any well formed XML below a
<code>&lt;resource&gt;</code> tag.</p>
<h6 id="code-3">Code</h6>
<pre class="prettyprint linenums"><code>&lt;xtriples&gt;
    &lt;configuration&gt;
    [...]
    &lt;/configuration&gt;
    &lt;collection&gt;
        &lt;resource&gt;
            &lt;!-- Any wellformed XML --&gt;
        &lt;/resource&gt;
        &lt;resource&gt;
            &lt;!-- Some more wellformed XML --&gt;
        &lt;/resource&gt;
    &lt;/collection&gt;
&lt;/xtriples&gt;</code></pre>
<h6 id="example-4-literal-resource-crawling-with-xml-resources">Example
4: Literal resource crawling with XML resources</h6>
<p><span data-template="app:link" data-template-href="$baseUrl/examples/gods/conf-04.xml" data-template-class="btn btn-info btn-mini">Configuration</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-04.xml" data-template-class="btn btn-info btn-mini">Result</span></p>
<h4 id="vocabularies">The &lt;vocabularies&gt; tag</h4>
<p>Below the <code>&lt;vocabularies&gt;</code> tag you can configure any
number of RDF vocabularies you would like to use for your statements.
Its comparable to the header of a SPARQL query where you declare your
vocabularies. Each <code>&lt;vocabulary&gt;</code> tag can have the
following attributes.</p>
<h6 id="reference-2">Reference</h6>
<table class="table table-bordered">
<thead>
<tr class="header">
<th>attributes</th>
<th>required</th>
<th>values</th>
<th>description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>prefix</td>
<td>yes</td>
<td>string</td>
<td>Sets the prefix for the vocabulary. This prefix can then be used in
the <code>prefix</code> attribute of a <code>&lt;subject&gt;</code>,
<code>&lt;predicate&gt;</code> or <code>&lt;object&gt;</code> tag (see
below).</td>
</tr>
<tr class="even">
<td>uri</td>
<td>yes</td>
<td>xsAnyURI</td>
<td>Sets the URI for the vocabulary.</td>
</tr>
</tbody>
</table>
<h6 id="code-4">Code</h6>
<pre class="prettyprint linenums"><code>&lt;xtriples&gt;
    &lt;configuration&gt;
        &lt;vocabularies&gt;
            &lt;vocabulary prefix=&quot;rdf&quot; uri=&quot;http://www.w3.org/1999/02/22-rdf-syntax-ns#&quot;/&gt;
            &lt;vocabulary prefix=&quot;dc&quot; uri=&quot;http://purl.org/dc/elements/1.1/&quot;/&gt;
            &lt;vocabulary prefix=&quot;owl&quot; uri=&quot;http://www.w3.org/2002/07/owl#&quot;/&gt;
        &lt;/vocabularies&gt;
        [...]
    &lt;/configuration&gt;
    [...]
&lt;/xtriples&gt;</code></pre>
<h4 id="triples">The &lt;triples&gt; tag</h4>
<p>Below the <code>&lt;triples&gt;</code> tag you can define any number
of <code>&lt;statement&gt;</code> patterns for the extraction. The
statement patterns are the core of the XTriples webservice.</p>
<pre class="prettyprint linenums"><code>&lt;triples&gt;
    &lt;statement&gt;[...]&lt;/statement&gt;
    &lt;statement&gt;[...]&lt;/statement&gt;
    &lt;statement&gt;[...]&lt;/statement&gt;
&lt;/triples&gt;</code></pre>
<h4 id="statement">The &lt;statement&gt; tag</h4>
<p>Each <code>&lt;statement&gt;</code> consists of exactly one
<code>&lt;subject&gt;</code>, <code>&lt;predicate&gt;</code> and
<code>&lt;object&gt;</code> tag. An optional
<code>&lt;condition&gt;</code> tag is allowed. Together they form a
statement pattern that will be applied to each XML resource that is
crawled by the webservice.</p>
<h6 id="reference-3">Reference</h6>
<table class="table table-bordered">
<thead>
<tr class="header">
<th>attributes</th>
<th>required</th>
<th>values</th>
<th>description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>repeat</td>
<td>no</td>
<td>integer and/or {XPATH/XQuery}</td>
<td>This will repeat the extraction of the statement pattern as many
times as the number set in the attribute. The value of the current
iteration is written to the <code>$repeatIndex</code> variable. The
attribute can contain a valid XPATH/XQuery expression in curly braces
that must result in an integer (no node sets allowed).</td>
</tr>
</tbody>
</table>
<h6 id="code-5">Code</h6>
<pre class="prettyprint linenums"><code>&lt;statement&gt;
    &lt;subject prefix=&quot;resource&quot;&gt;//id&lt;/subject&gt;
    &lt;predicate prefix=&quot;rdf&quot;&gt;type&lt;/predicate&gt;
    &lt;object prefix=&quot;skos&quot; type=&quot;uri&quot;&gt;/string(&quot;Concept&quot;)&lt;/object&gt;
&lt;/statement&gt;</code></pre>
<p>The code above results in a skos statement for each resource from the
configured XML repository.</p>
<h6 id="example-5-foaf-statement-for-one-resource">Example 5: FOAF
statement for one resource</h6>
<p><span data-template="app:link" data-template-href="$baseUrl/examples/gods/1.xml" data-template-class="btn btn-info btn-mini">XML</span> <span data-template="app:link" data-template-href="$baseUrl/examples/gods/conf-05.xml" data-template-class="btn btn-info btn-mini">Configuration</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-05.xml" data-template-class="btn btn-info btn-mini">Result</span></p>
<h4 id="subject">The &lt;subject&gt; tag</h4>
<p>The <code>&lt;subject&gt;</code> tag of a statement pattern can
either result in an URI or a blank node. In case of a blank node the
blank node must have been created already by an earlier
<code>&lt;object&gt;</code> tag.</p>
<h6 id="code-6">Code</h6>
<pre class="prettyprint linenums"><code>&lt;statement&gt;
    &lt;subject prefix=&quot;###MY_VOCABULARY_PREFIX###&quot;&gt;//id&lt;/subject&gt;
    [...]
&lt;/statement&gt;</code></pre>
<p>In the above example, the XPATH expression will fetch the id value
from each crawled resource. It is used together with the
<code>prefix</code> attribute to construct the subject URIs.</p>
<h6 id="reference-4">Reference</h6>
<table class="table table-bordered">
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th>attributes</th>
<th>required</th>
<th>values</th>
<th>description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>prefix</td>
<td>no</td>
<td>string</td>
<td>The <code>prefix</code> attribute can contain a value defined in one
of the vocabularies&#39; <code>prefix</code> attributes. This binds the
<code>&lt;subject&gt;</code> to a <code>&lt;vocabulary&gt;</code>
namespace. During exraction the value of the <code>prefix</code>
attribute is substituted with the URI that has been defined for the
vocabulary&#39;s <code>uri</code> attribute. Similar to the prefix concept
known from SPARQL.</td>
</tr>
<tr class="even">
<td>type</td>
<td>no</td>
<td><ul>
<li>bnode</li>
</ul></td>
<td>Only needed for connecting blank nodes. When you set the type of a
<code>&lt;subject&gt;</code> tag to <em>bnode</em>, then you should
apply the same identifier that has already been created by an earlier
<code>&lt;object&gt;</code> tag expression. This will make the former
object (blank node) the subject of a new statement.</td>
</tr>
<tr class="odd">
<td>resource</td>
<td>no</td>
<td>xsAnyURI</td>
<td>If you set the <code>resource</code> attribute to a valid URL for an
external XML document, this URL will be fetched during extraction and
the <code>&lt;subject&gt;</code> XPATH/Xquery will be executed on the
external XML rather than the XML of the current resource.</td>
</tr>
<tr class="even">
<td>prepend</td>
<td>no</td>
<td>string + {XPATH/XQuery}</td>
<td>The <code>prepend</code> attribute is handy if you need to prepend a
value to the current patterns XPATH/XQuery result. The attribute value
should contain a valid XPATH/XQuery expression in curly braces that
results in a string (no node sets allowed). This expression will be
executed <em>after</em> the <code>&lt;subject&gt;</code> expression and
it&#39;s result will be <em>prepended</em> to the overall result.</td>
</tr>
<tr class="odd">
<td>append</td>
<td>no</td>
<td>string + {XPATH/XQuery}</td>
<td>The <code>append</code> attribute works the same as the
<code>prepend</code> attribute only that the result will be
<em>appended</em> to the overall result.</td>
</tr>
</tbody>
</table>
<h5 id="examples">Examples</h5>
<h6 id="example-6-extracting-a-subject-uri">Example 6: Extracting a
subject URI</h6>
<p><span data-template="app:link" data-template-href="$baseUrl/examples/gods/conf-06.xml" data-template-class="btn btn-info btn-mini">Configuration</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-06.xml" data-template-class="btn btn-info btn-mini">Result</span></p>
<h6 id="example-7-creating-a-subject-blank-node">Example 7: Creating a
subject blank node</h6>
<p><span data-template="app:link" data-template-href="$baseUrl/examples/gods/conf-07.xml" data-template-class="btn btn-info btn-mini">Configuration</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-07.xml" data-template-class="btn btn-info btn-mini">Result</span></p>
<h6 id="example-8-including-a-value-from-an-external-xml-resource-in-the-subject">Example
8: Including a value from an external XML resource in the subject</h6>
<p><span data-template="app:link" data-template-href="$baseUrl/examples/gods/conf-08.xml" data-template-class="btn btn-info btn-mini">Configuration</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-08.xml" data-template-class="btn btn-info btn-mini">Result</span></p>
<h6 id="example-9-prepend-and-append-values-to-the-subject-result">Example
9: Prepend and append values to the subject result</h6>
<p><span data-template="app:link" data-template-href="$baseUrl/examples/gods/conf-09.xml" data-template-class="btn btn-info btn-mini">Configuration</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-09.xml" data-template-class="btn btn-info btn-mini">Result</span></p>
<h4 id="predicate">The &lt;predicate&gt; tag</h4>
<p>The <code>&lt;predicate&gt;</code> tag of a statement pattern
contains the property URIs of the vocabularies defined in the
<code>&lt;vocabularies&gt;</code> section of the configuration. The
final result of a predicate expression must always be an URI. The
predicate tag mostly contains simple property strings. But it is also
possible to execute an XPATH/XQuery in the tag or retrieve a value from
an external XML resource by using the <code>&lt;resource&gt;</code>
attribute.</p>
<h6 id="code-7">Code</h6>
<pre class="prettyprint linenums"><code>&lt;statement&gt;
    [...]
    &lt;predicate prefix=&quot;###MY_VOCABULARY_PREFIX###&quot;&gt;###MY_PROPERTY###&lt;/subject&gt;
    [...]
&lt;/statement&gt;</code></pre>
<h6 id="reference-5">Reference</h6>
<table class="table table-bordered">
<thead>
<tr class="header">
<th>attributes</th>
<th>required</th>
<th>values</th>
<th>description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>prefix</td>
<td>yes</td>
<td>string</td>
<td>The required <code>prefix</code> attribute of the
<code>&lt;predicate&gt;</code> must contain a value defined in a
vocabulary&#39;s <code>prefix</code> attribute. This binds the
<code>&lt;predicate&gt;</code> to a <code>&lt;vocabulary&gt;</code>
namespace. The value of the <code>prefix</code> attribute is substituted
with the URI that has been defined in the vocabulary&#39;s <code>uri</code>
attribute.</td>
</tr>
<tr class="even">
<td>resource</td>
<td>no</td>
<td>xsAnyURI</td>
<td>If you set the <code>resource</code> attribute to a valid URL for an
external XML document, this URL will be fetched during extraction and
the <code>&lt;subject&gt;</code> XPATH/Xquery will be executed on the
external XML rather than the XML of the current resource.</td>
</tr>
<tr class="odd">
<td>prepend</td>
<td>no</td>
<td>string + {XPATH/XQuery}</td>
<td>The <code>prepend</code> attribute is handy if you need to prepend a
value to the current patterns XPATH/XQuery result. The attribute value
should contain a valid XPATH/XQuery expression in curly braces that
results in a string (no node sets allowed). This expression will be
executed <em>after</em> the <code>&lt;predicate&gt;</code> expression
and it&#39;s result will be <em>prepended</em> to the overall result.</td>
</tr>
<tr class="even">
<td>append</td>
<td>no</td>
<td>string + {XPATH/XQuery}</td>
<td>The <code>append</code> attribute works the same as the
<code>prepend</code> attribute only that the result will be
<em>appended</em> to the overall result.</td>
</tr>
</tbody>
</table>
<h4 id="object">The &lt;object&gt; tag</h4>
<p>The <code>&lt;object&gt;</code> tag of a statement pattern can either
result in an URI, a literal value or a blank node. Literal values can be
typed or tagged with a language code. In case of a blank node, the
object expression should lead to a unique identifier for the node.</p>
<h6 id="code-8">Code</h6>
<pre class="prettyprint linenums"><code>&lt;statement&gt;
    [...]
    &lt;object prefix=&quot;###MY_VOCABULARY_PREFIX###&quot; type=&quot;uri&quot;&gt;###MY_VALUE###&lt;/object&gt;
    [...]
    &lt;object type=&quot;literal&quot; lang=&quot;en&quot;&gt;###MY_VALUE###&lt;/object&gt;
    [...]
    &lt;object type=&quot;literal&quot; datatype=&quot;integer&quot;&gt;###MY_VALUE###&lt;/object&gt;
    [...]
    &lt;object type=&quot;bnode&quot;&gt;###MY_UNIQUE_ID###&lt;/object&gt;
&lt;/statement&gt;</code></pre>
<h6 id="reference-6">Reference</h6>
<table class="table table-bordered">
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th>attributes</th>
<th>required</th>
<th>values</th>
<th>description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>prefix</td>
<td>no</td>
<td>string</td>
<td>If the result of the <code>&lt;object&gt;</code> tag is a URI, the
<code>prefix</code> attribute can be used to bind the
<code>&lt;object&gt;</code> to a defined <code>&lt;vocabulary&gt;</code>
namespace. The value of the <code>prefix</code> attribute is substituted
with the URI that has been defined in the according vocabulary&#39;s
<code>uri</code> attribute. Similar to the prefix concept known from
SPARQL.</td>
</tr>
<tr class="even">
<td>type</td>
<td>no</td>
<td><ul>
<li>uri</li>
<li>literal</li>
<li>bnode</li>
</ul></td>
<td>If the value is set to <em>uri</em>, the final result of the object
expression should be a xsAnyURI. The <code>&lt;prefix&gt;</code>
attribute can be used to bind a vocabulary namespace to the object
value. Alternatively, you can of course construct or extract full URIs
out of values in the current resource&#39;s XML without using a prefix. If
the value is set to <em>literal</em>, a plain string value is expected
as the result of the object expression. This value can then be typed
using the <code>&lt;datatype&gt;</code> attribute or tagged with a
language attribute by using the <code>&lt;lang&gt;</code> attribute. If
the value is set to <em>bnode</em> the result of the object expression
should be a unique identifier (see below for more details about blank
nodes and some examples).</td>
</tr>
<tr class="odd">
<td>resource</td>
<td>no</td>
<td>xsAnyURI</td>
<td>If you set the <code>resource</code> attribute to a valid URL for an
external XML document, this URL will be fetched during extraction and
the <code>&lt;subject&gt;</code> XPATH/Xquery will be executed on the
external XML rather than the XML of the current resource.</td>
</tr>
<tr class="even">
<td>lang</td>
<td>no</td>
<td>ISO code</td>
<td>You can language tag your object literals by using this attribute.
Set the attribute value to one of the ISO language codes.</td>
</tr>
<tr class="odd">
<td>datatype</td>
<td>no</td>
<td>XML Schema datatype</td>
<td>You can type your object literals with this attribute. The attribute
value can contain any of the official data types from XML schema (like
integer, float, double, decimal, time, date etc.)</td>
</tr>
<tr class="even">
<td>prepend</td>
<td>no</td>
<td>string + {XPATH/XQuery}</td>
<td>The <code>prepend</code> attribute is handy if you need to prepend a
value to the current patterns XPATH/XQuery result. The attribute value
should contain a valid XPATH/XQuery expression in curly braces that
results in a string (no node sets allowed). This expression will be
executed <em>after</em> the <code>&lt;object&gt;</code> expression and
it&#39;s result will be <em>prepended</em> to the overall result.</td>
</tr>
<tr class="odd">
<td>append</td>
<td>no</td>
<td>string + {XPATH/XQuery}</td>
<td>The <code>append</code> attribute works the same as the
<code>prepend</code> attribute only that the result will be
<em>appended</em> to the overall result.</td>
</tr>
</tbody>
</table>
<h6 id="example-10-creating-an-object-uri">Example 10: Creating an
object URI</h6>
<p><span data-template="app:link" data-template-href="$baseUrl/examples/gods/conf-10.xml" data-template-class="btn btn-info btn-mini">Configuration</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-10.xml" data-template-class="btn btn-info btn-mini">Result</span></p>
<h6 id="example-11-creating-a-typed-object-literal">Example 11: Creating
a typed object literal</h6>
<p><span data-template="app:link" data-template-href="$baseUrl/examples/gods/conf-11.xml" data-template-class="btn btn-info btn-mini">Configuration</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-11.xml" data-template-class="btn btn-info btn-mini">Result</span></p>
<h6 id="example-12-creating-a-language-tagged-literal">Example 12:
Creating a language tagged literal</h6>
<p><span data-template="app:link" data-template-href="$baseUrl/examples/gods/conf-12.xml" data-template-class="btn btn-info btn-mini">Configuration</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-12.xml" data-template-class="btn btn-info btn-mini">Result</span></p>
<h6 id="example-13-including-a-value-from-an-external-resource-in-the-object">Example
13: Including a value from an external resource in the object</h6>
<p><span data-template="app:link" data-template-href="$baseUrl/examples/gods/conf-13.xml" data-template-class="btn btn-info btn-mini">Configuration</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-13.xml" data-template-class="btn btn-info btn-mini">Result</span></p>
<h4 id="condition">The &lt;condition&gt; tag</h4>
<p>Sometimes a statement pattern should only be applied to resources if
a specific condition matches. The &lt;condition&gt; tag allows you to
define an expression and only if the result returns TRUE the statement
pattern will be applied to the resource.</p>
<h6 id="code-9">Code</h6>
<pre class="prettyprint linenums"><code>&lt;statement&gt;
    &lt;condition&gt;/image&lt;/condition&gt;
    &lt;subject type=&quot;uri&quot;&gt;/image/@url&lt;/subject&gt;
    &lt;predicate prefix=&quot;rdf&quot;&gt;type&lt;/predicate&gt;
    &lt;object prefix=&quot;foaf&quot; type=&quot;uri&quot;&gt;Image&lt;/object&gt;
&lt;/statement&gt;</code></pre>
<p>The above statement pattern would only be applied to resources that
have an image tag. If there is no image tag, the XPATH returns empty and
the statement pattern is not executed.</p>
<h6 id="example-14-applying-a-condition-to-a-statement-pattern">Example
14: Applying a &lt;condition&gt; to a statement pattern</h6>
<p><span data-template="app:link" data-template-href="$baseUrl/examples/gods/conf-14.xml" data-template-class="btn btn-info btn-mini">Configuration</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-14.xml" data-template-class="btn btn-info btn-mini">Result</span></p>
<h3 id="advanced-configuration">Advanced configuration</h3>
<h4 id="variables">Context variables</h4>
<p>The context node for each subject/predicate/object expression is
always the resource that is currently crawled. You can reference it with
&quot;.&quot; in your expressions or by using the <code>$currentResource</code>
variable. When crawling single file repositories where resources consist
of repeating nodes in one XML, it is also possible to walk above the
resource node by using &quot;..&quot;.</p>
<h6 id="reference-7">Reference</h6>
<table class="table table-bordered">
<thead>
<tr class="header">
<th>variable</th>
<th>description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>$currentResource</td>
<td>The <code>$currentResource</code> variable contains the full XML
content of the current resource. It can be used in all XQuery functions
and XPATH expressions of the XTriples webservice (see example
below).</td>
</tr>
<tr class="even">
<td>$externalResource</td>
<td>Same as $currentResource but for contexts where you load an external
XML resource instead of the current one using the <code>resource</code>
attribute in a subject, predicate or object tag.</td>
</tr>
<tr class="odd">
<td>$resourceIndex</td>
<td>The <code>$resourceIndex</code> variable contains the number of the
XML resource currently crawled.</td>
</tr>
<tr class="even">
<td>$repeatIndex</td>
<td>The <code>$repeatIndex</code> variable contains the number of the
extraction iteration triggered by the <code>repeat</code> attribute of a
statement pattern.</td>
</tr>
</tbody>
</table>
<h6 id="example-15-using-the-currentresource-variable-in-statement-patterns">Example
15: Using the $currentResource variable in statement patterns</h6>
<p><span data-template="app:link" data-template-href="$baseUrl/examples/gods/conf-15.xml" data-template-class="btn btn-info btn-mini">Configuration</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-15.xml" data-template-class="btn btn-info btn-mini">Result</span></p>
<h6 id="example-16-using-the-repeatindex-variable-in-statement-patterns">Example
16: Using the $repeatIndex variable in statement patterns</h6>
<p><span data-template="app:link" data-template-href="$baseUrl/examples/gods/conf-16.xml" data-template-class="btn btn-info btn-mini">Configuration</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-16.xml" data-template-class="btn btn-info btn-mini">Result</span></p>
<h4 id="oneton">1:n statements</h4>
<p>It is possible to create 1:n statements with a single statement
pattern. This happens automatically when an XPATH/XQuery in the
<code>object</code> part of a statement pattern yields a node set. The
subject and predicate are then repeated for each node of the result set,
creating n statements in total, each with the same subject and predicate
but with different object values.</p>
<h6 id="example-17-creating-a-1n-statement-with-an-object-node-set">Example
17: Creating a 1:n statement with an object node set</h6>
<p><span data-template="app:link" data-template-href="$baseUrl/examples/gods/conf-17.xml" data-template-class="btn btn-info btn-mini">Configuration</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-17.xml" data-template-class="btn btn-info btn-mini">Result</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-17.xml&amp;format=svg" data-template-class="btn btn-info btn-mini">SVG</span></p>
<h4 id="ntoone">n:1 statements</h4>
<h6 id="example-18-creating-a-n1-statement-with-a-subject-node-sets">Example
18: Creating a n:1 statement with a subject node sets</h6>
<p>It is also possible to create n:1 statements with a single statement
pattern. The technique is the same as with 1:n statements, with the
difference that this time the XQuery/XPATH of the <code>subject</code>
part of the statement pattern yields a node set. The predicate and
object are then repeated for each node of the result set using a
different subject value.</p>
<p><span data-template="app:link" data-template-href="$baseUrl/examples/gods/conf-18.xml" data-template-class="btn btn-info btn-mini">Configuration</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-18.xml" data-template-class="btn btn-info btn-mini">Result</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-18.xml&amp;format=svg" data-template-class="btn btn-info btn-mini">SVG</span></p>
<h4 id="ntom">n:m statements</h4>
<p>In a use case where n-subjects should be bound to m-objects with a
single statement pattern, the same rules as described above apply. In a
n:m case both, the <code>subject</code> and the <code>object</code>
expressions yield node sets. The webservice then iterates over all nodes
of the subject result set and connects them to all nodes from the object
result set.</p>
<h6 id="example-19-creating-nm-statements-in-a-single-statement-pattern">Example
19: Creating n:m statements in a single statement pattern</h6>
<p><span data-template="app:link" data-template-href="$baseUrl/examples/gods/conf-19.xml" data-template-class="btn btn-info btn-mini">Configuration</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-19.xml" data-template-class="btn btn-info btn-mini">Result</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-19.xml&amp;format=svg" data-template-class="btn btn-info btn-mini">SVG</span></p>
<h3 id="errors">Error handling and debugging</h3>
<p>Quite naturally when writing XPATH/XQuery expressions on a given XML,
there will be some errors (like typecast errors etc.) or unexpected
results (like empty node sets etc.). XTriples tries to handle such
errors transparently. The strategy is not to terminate query execution
due to a fatal error but to catch it and then pass a meaningful error
description back to the user.</p>
<p>The easiest way to debug unexpected outcomes is to use the internal
XTriples result format. This format is generated right before the
transformation to RDF and contains all results of all statement
expressions in a structure similar to the original configuration.</p>
<p>In this format it is easy to identify XPATH expressions for subjects,
predicates or objects that came out empty or see the error messages
thrown by XQuery functions. All that needs to be done to get the
internal format for debugging is to append the call to the webservice
with a <code>&amp;format=xtriples</code> parameter.</p>
<h6 id="example-20-using-the-internal-xtriples-result-format-for-debugging-purposes">Example
20: Using the internal xtriples result format for debugging
purposes</h6>
<p><span data-template="app:link" data-template-href="$baseUrl/examples/gods/conf-20.xml" data-template-class="btn btn-info btn-mini">Configuration</span> <span data-template="app:link" data-template-href="extract.xql?configuration=$baseUrl/examples/gods/conf-20.xml&amp;format=xtriples" data-template-class="btn btn-info btn-mini">Result</span></p>
<h3 id="components">Webservice components</h3>
<p>XTriples is built on top of some great software packages. The
foundation for XTriples is the <a href="http://exist-db.org/exist/apps/homepage/index.html">eXist XML
database</a>. The RDF transformations are done with the <a href="https://any23.apache.org/">Apache any23</a> webservice. For SVG
graph rendering, the <a href="http://rhizomik.net/html/redefer/rdf2svg-form/">Redefer
rdf2svg</a> webservice is used. A nice and simple software package for
vizualising RDF graphs with JavaScript is the <a href="http://graves.cl/visualRDF/?url=http://graves.cl/visualRDF/">visualRDF</a>
webservice.</p>
<p><a href="resources/images/process.png"><img src="data:image/png;base64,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" alt="process chain of xtriples" /></a></p>
<h3 id="setup">Setup your own instance</h3>
<h4 id="exist">eXist XML database</h4>
<p>First of all install an instance of eXist on your local computer or a
server of your choice. You can find the eXist packages and the
installation instructions on the eXist webpage: <a href="http://exist-db.org/exist/apps/homepage/index.html">http://exist-db.org/exist/apps/homepage/index.html</a>.
Once eXist is installed and running, grab the latest XTriples XAR file
from here: <a href="http://download.spatialhumanities.de/ibr/">http://download.spatialhumanities.de/ibr/</a>.
Alternatively you can build the XAR file yourself from the latest
sources on <a href="https://github.com/spatialhumanities/xtriples">GitHub</a>. Once
you have the XAR, simply install it via the eXist dashboard. Finally
adapt the value of the <code>$xtriplesWebserviceURL</code> variable in
<code>extract.xql</code> to the URL of your instance of XTriples.</p>
<p>Depending on how independent you want to run your instance of
XTriples, you can optionally install local instances of the
<em>any23</em> and <em>redefer</em> webservices. If you do this dont
forget to adapt the <code>$any23WebserviceURL</code>,
<code>$redeferWebserviceURL</code> and
<code>$redeferWebserviceRulesURL</code> in <code>extract.xql</code> to
the URLs on which you run these webservices.</p>
<h4 id="any23">Any23 webservice</h4>
<p>You can download the latest version of Apache Any23 right here: <a href="https://any23.apache.org/download.html">https://any23.apache.org/download.html</a>.
Check out the <a href="https://any23.apache.org/install.html">installation
instructions</a>.</p>
<h4 id="rhizomik">Redefer webservice</h4>
<p>You can download and install the latest version of the Redefer
rdf2svg from here: <a href="https://github.com/rhizomik/redefer-rdf2svg">https://github.com/rhizomik/redefer-rdf2svg</a>.</p>
</section>
<section id="outline" class="span4">
<h3>Outline</h3>
<ol>
<li><a href="#background">Background</a></li>
<li><a href="#requests">Requests</a></li>
<li><a href="#basic-configuration">Basic configuration</a>
<ul>
<li><a href="#collection">&lt;collection&gt;</a></li>
<li><a href="#vocabularies">&lt;vocabularies&gt;</a></li>
<li><a href="#triples">&lt;triples&gt;</a></li>
<li><a href="#statement">&lt;statement&gt;</a></li>
<li><a href="#subject">&lt;subject&gt;</a></li>
<li><a href="#predicate">&lt;predicate&gt;</a></li>
<li><a href="#object">&lt;object&gt;</a></li>
<li><a href="#condition">&lt;condition&gt;</a></li>
</ul></li>
<li><a href="#advanced-configuration">Advanced configuration</a>
<ul>
<li><a href="#variables">Context variables</a></li>
<li><a href="#oneton">1:n statements</a></li>
<li><a href="#ntoone">n:1 statements</a></li>
<li><a href="#ntom">n:m statements</a></li>
</ul></li>
<li><a href="#errors">Error handling and debugging</a></li>
<li><a href="#components">Webservice components</a></li>
<li><a href="#setup">Setup your own instance</a>
<ul>
<li><a href="#exist">eXist XML database</a></li>
<li><a href="#any23">Apache any23 webservice</a></li>
<li><a href="#rhizomik">Rhizomik RDF to SVG webservice</a></li>
</ul></li>
</ol>
</section>
<section id="schema" class="span4">
<h3>Schema</h3>
<p>Check out the RelaxNG <a href="xtriples.rng">schema</a> for an exact
documentation of all configuration options.</p>
</section>
</div>
</div>
</div>
</div>
