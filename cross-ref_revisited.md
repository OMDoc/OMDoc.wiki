Discussion for ticket:1539

The new specification should be as close to OMDoc 1.2 as possible, minimizing the changes by e.g. not introducing too many new elements. We start with an analysis of LaTeX and semantic markup formats, such as Dita, CNXML, DocBook, and XHTML+RDF, in particular, at their cross-reference and embed-operators.

# hyperlinks (reference to web resources)
* LaTeX: \url{URL} (label is the URL), \href{label}{URL} (manual label)
* Dita: <xref href="URL">label</xref>
* CNXML: <link url="URL">label</link>
* DocBook: <ulink url="URL">label</ulink> (uline=url link)
* XHTML+RDFa: as in HTML, but links can be typed (e.g. `<a href="URL" rel="type">`) and need not be visible nor clickable (e.g. `<link rel="type" href="...">` in the page head)
* OMDoc1.2: <link href="URL">label</link>

# bibliographic cross references (allow to reference non-electronic resources)
* LaTeX: \cite{ID} (label is generated automatically from the item with ID given a specific bibliographystyle)
* Dita: <cite>title</cite> (identifies the title of the resource. Its keyref attribute allows e.g. to specify the location of the cited material (not yet supported by Dita processors).)
* CNXML: <cite url="...">STRING</cite>
* DocBook: <citation>STRING</citation> (the content is assumed to be a reference string, perhaps identical to an abbreviation of an entry in a bibliography)
* [XHTML+RDF](http://www.w3.org/TR/rdfa-syntax/#relValues): <span rel="cite" resource="URL">title</span> 
* OMDoc 1.2: <ref type="cite" xref="..." /> (points to an OMDoc reference (element reference), label is generated)

# document cross-references (within and across documents)
* LaTeX: \hyperlink{label}{ID} (manual label), \ref{ID} (label is generated, used for figures, tables, sections, etc.)
* Dita: <xref href="IDREF">label</xref> (points to another DITA topic in the same file (IDREF=#topic), to a specific element inside the topic (IDREF=#topic/el-id), or to topics/elements in another file (IDREF=./file#topic), the label is optional, processing system uses title of the referenced resource to generate a label in the output document --- e.g. for <a href="">label</a> in XHTML, an optional type indicates whether the link targets at a figure, table, footnote, topic, etc., an optional format attribute specifies the format of the target resource, e.g. DIAT, PDF, or HTML) or <term></term> to mark terms that require further definitions (definiendum), an optional keyref attribute allows to link to the definition (definiens) e.g. in a glossary (not yet supported by Dita processors)
* CNXML: <link document="..." target-id="..." strength="...">label</link> as well as <term document="..." target-id="...">STRING</term> for interlinking symbols and definitions
* DocBook: <xref linkend="IDREF" endterm="IDREF"> (linkend specifies the ID of referenced element, the optional endterm attribute specifies an element, which content can be used as label, otherwise the label is generated) or <link linkend="IDREF" endterm="IDREF">label</link> (no generation of the label) or <olink localinfo="STRING"></olink> (indirect addressing through another entity)
* XHTML+RDFa: as in HTML (`<a name="id">`, or `@id` attribute, then use `document-URL#id` as link target), but cross-refs can be typed
* OMDoc: e.g. <method xref="..."/>, <definition for="..."/>

# embedding cross references
* LaTeX: \include{filename} and \input{filename}
* Dita: <topicref navtitle="label" href="IDREF" /> (embeds a topic or dita map or external web resource, can be nested to express document structures (or table of contents) used to generate navigations, navtitle specifies the title of the topic as it will appear in a navigation)
* CNXML see ticket:1540
* DocBook: <xi:include xmlns:xi="http://www.w3.org/2001/XInclude" href="intro.xml" /> (very sophisticated approach, not all functionality is mentioned here: granular embedding is provided by adding an xpointer attribute, if no xpointer is given the whole file starting from the root element is copied to the parent during the flattening, the referenced file has a complete DocType declaration that identifies its type, e.g. chapter, part, section; The href value in an XInclude can be an absolute path, a relative path, an HTTP URL that accesses a web server, or any other URI; if the href attribute is omitted and a xpointer is given, XInclude can be used to repeat parts of the current document, XInclude can provide a fallback if e.g. the referenced file cannot be found)
* XHTML+RDFa: none really, would be realizable involving JavaScript though
* OMDoc1.2: <ref type="include" xref="...">

# REF revisited
* ref should only be used as include operator (the former type=include attribute)

* for the conversion of refs into a table of content or navi, we need labels. These can be manually specified. If no label is given the title/name/xml:id of the referenced element is used (analogously to the Dita xref element). We need to discuss how this label is marked up, according to Dita it would be

	
	<ref xref="...">label</ref> (manual label) or 
	<ref xref="..."></ref> (generate label from the referenced item)
	

We also need to specify what should be taken as a fallback label. We consider the DC title metadata field most appropriate. If that is not given, we fall back to the value of the @name attribute (where it exists), and finally to @xml:id.

* refs can be embedded at any point in an OMDoc document
* refs can reference (and thus replace) any addressable OMDoc item, e.g. the following is possible:
	
	<omtext>
	  <CMP></CMP>
	  <ref xref=".." />
	</omtext>
	

* omgroup element (not a "narrative" tag) is used as container element for refs and to structure/ group them. It can have a type in order to associate presentational information for the human-readable output document (e.g. encoded in XSLT or CSS). The markup of the type is to be discussed. Here we distinguish between a pragmatic and a strict syntax (the former can be translated into the latter). The strict syntax will be RDFa and have a formal semantics.

Pragmatic mark up with type attribute:
	
	to be done
	

Strict mark up in RDFa:
	
	to be done
	

* validation is only provided for flattened document. see ticket:1541

* we should check out DocBook http://www.sagehill.net/docbookxsl/ModularDoc.html#UsingXinclude for further functionality

# Variants
* refs can be annotated with an ic attribute providing their characteristics (or properties)

* refs with common characteristics can be grouped as variants, such a group is called a variant specification. Variant specifications are annotated with variant dimensions in which the refs relate, the markup is to be discussed. For example, we can reuse the omgroup element or introduce a new element, e.g. a variant element (as proposed in MathUI 2007).

	
	<variant theory="my.dimensions" vardim="language,area">
	  <ref ic="language:en,area:math" xref="#text1" />
	  <ref ic="language:de,area:physics" xref="#text2" />
	</variant>
	
	<theory xml:id="my.dimensions">
	  <symbol name="area" />
	  <symbol name="math"/>
	  <symbol name="physics"/>
	  <symbol name="language" />
	  <symbol name="en"/>
	  <symbol name="de"/>
	</theory>
	

In our example above, the vardim attribute specifies in which variant dimensions the refs relate. The ic attribute points to the specific properties of the variant texts in these dimensions. The value of ic and vardim address symbols, which are defined in an OMDoc theory. This theory thus defines the variant dimensions and values used in the variant specification. It is specified by the theory attribute.

# CITE
* ref with type=cite should no longer used
* instead a new element can be introduced, e.g. a cite element. A citation can point to a url, bibliographic entry, or other OMDoc item. The cite element can have an optional label. If left blank the label is generated (the generation depends on the type of the referenced item, i.e. is different for bibliographic entry, urls, and other OMDoc elements).

# NARCON
Dita provides a sophisticated infrastructure that separates content and narrative concept. In contrast to OMDoc 1.2., content fragments are maintained separately and are not embedded in other documents in order to be reused. Dita cannot provide self-contained document and is thus not a document mark-up format, rather an information architecture. However, we need to provide self-contained documents if systems should be able to exchange them.

The question to be discuss is whether we should only exchange flattened documents (self-contained documents without ref tags) or whether we need to introduce a markup that combines a contracted document and the content referenced by its ref tags. I personally believe that the narrative content markup (narcon markup) should be omitted. The maintenance of extracted content should be handled by the processing system and not the markup format (as it is done by all the above markup formats).

However, if we should nevertheless want the narcon markup, we can build on what is already part of the OMDoc specifications: A revision of OMDoc has replaced the former omgroup element with an omdoc element, which can be arbitrary nested. These nested omdoc elements represent a document's structure. They can include content or ref elements. For embedding the content referenced by the ref element, we use the OMDoc 1.2 ignore elements. It can be nested. Content can also be stored outside the document, using omdoc and ignore elements it can be arbitrary nested.

	
	<omdoc xml:id="doc1">
	  <omdoc>
	    <ref type="include" xref="#enum"/>
	    <ref type="include" xref="#t3"/>
	  </omdoc>
	  <ref type="include" xref="#st1"/>
	
	  <ignore type="targets">
	    <omdoc xml:id="enum" type="enumeration">
	      <ref xref="#t1"/>
	      <ref xref="#t2"/>
	    </omdoc>
	    <omtext xml:id="t1">T1</omtext>
	    <omtext xml:id="t2">T2</omtext>
	    <omtext xml:id="t3">T3</omtext>
	    <omdoc xml:id="st1">slide</omdoc>
	  </ignore>
	</omdoc>
	