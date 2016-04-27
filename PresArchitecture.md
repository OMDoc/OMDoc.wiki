[[PageOutline]]
----
NOTE: This is the OMDoc1.2 presentation architecture; it is no longer supported by supported software. You should use the [jomdoc:WikiStart JOMDoc] system and the new notation architecture. Please contact [wiki:MailingLists the OMDoc mailing list] for details.
----

# A two-level approach 
      
Mathematical texts often carry typographic conventions that cannot be determined by
general principles alone. In order to accomodate this, OMDoc provides a limited
functionality for embedding style information into the document. The general approach is
not to provide general-purpose presentational primitives that can be sprinkled over the
document, since that would distract the author from the mathematical content, but to
support the specification of general style information for OMDoc elements and mathematical
symbols in separate elements.
      
From this information we can then generate specialized style sheets that do the actual
transformation. So we have a two-level approach: The OMDoc files only specify information
from which presentation stylesheets can be generated in multiple steps.
      
This has the advantage that we can specify presentation information as part of the content
and re-use it flexibly wherever this content is referenced.
      
# Specification of Presentation Information

There are multiple possibilities for specifying the presentation of mathematical symbols
and OMDoc elements, for details see [the OMDoc specification](http://omdoc.org/pubs/omdoc1.2.pdf).
We will go over some examples here.

To specify the presentation of a symbol in OMDoc, we add an element
	
	<presentation for="forall" parent="OMBIND" separator=".">
	  <use format="TeX">\forall</use>
	  <use format="html|pmml">&amp;#8704;</use>
	  <use format="cmml" element="forall"/>
	</presentation>
	 

to the document that specifies the symbol itself. In this example, the presentation of the
universal quantifier is specified for occurrences of the symbol inside an `OMBIND`
element. The `presentation` element specifies that TeX/LaTeX should use the macro
`\forall`, whereas HTML and presentation MathML should use the unicode character
`&#8704;` with the decimal number 8704 (which gives us the same glyph as the TeX
macro). Content MathML will use the empty element `<forall/>`.

A `presentation` element like 
	
	<presentation for="eq" parent="OMA" fixity="infix" precedence="700">
	  <use  format="default">=</use>
	</presentation>
	 
specifies that equality should inside an application should be treated as a binary infix
operator with precedence 700 (for bracket elision).
      
# A worked Example 
      
Let us now consider a small example: We have an OMDoc document 
[source:branches/omdoc-1.2/examples/varia/presex.omdoc presex.omdoc], 
which uses symbols from the OpenMath content dictionaries 
[source:branches/omdoc-1.2/examples/omstd/arith1.omdoc arith1.omdoc]
and
[source:branches/omdoc-1.2/examples/omstd/relation1.omdoc relation1.omdoc], 
and we want to present it in html.

1. Generate (using [source:branches/omdoc-1.2/xsl/expres.xsl expres.xsl])
    the style sheets 
    [source:branches/omdoc-1.2/examples/omstd/arith1-tmpl.xsl arith1-tmpl.xsl] and 
    [source:branches/omdoc-1.2/examples/omstd/relation1-tmpl.xsl relation1-tmpl.xsl]
    that contain the XSLT templates induced by the presentation. This has to be done 
    for all the documents that define symbols used in `test.omdoc`. If these are standard mathematical libraries, such as the OpenMath 
    [source:branches/omdoc-1.2/examples/omstd core content dictionaries], this will already have been done for you.
1. Generate (using [source:branches/omdoc-1.2/xsl/exincl.xsl exincl.xsl])
    a style sheet 
    [source:branches/omdoc-1.2/presex-incl.xsl presex-incl.xsl]
    includes all the `-tmpl.xsl` style sheets generated in the previous steps. 
1. finally bind together the inclusion style sheet from the last step with the
    generic html transformation in a style sheet 
    [source:branches/omdoc-1.2/examples/varia/presex2html.xsl presex2html.xsl],
    which can be applied to 
    [source:branches/omdoc-1.2/examples/varia/presex.omdoc presex.omdoc] to obtain
    [source:branches/omdoc-1.2/examples/varia/presex.html presex.html].

This process can be automated by `Makefiles`, see for instance the 
[source:branches/omdoc-1.2/examples/varia/Makefile Makefile] responsible for
`presex.omdoc` (the real work is done in the included 
[source:branches/omdoc-1.2/lib/Makefile.vars Makefile.vars] and 
[source:branches/omdoc-1.2/lib/Makefile.in Makefile.in].

# Internationalization 

These style sheets are internationalized. If you set the `TargetLanguage` parameter
to the relevant ISO 639 two-letter country codes (`en` German, `fr` Dutch...), then they will pick up the
appropriate 
[source:branches/omdoc-1.2/xsl/locale.xml localized keywords] 
from the file
[source:branches/omdoc-1.2/xsl/locale-default.xml locale-default.xml].
Of course, mathematical texts elements in the OMDoc also have to exist in translated form, in order to get a fully localized version of the OMDoc.