see ticket:1542

# Related Terminologies

## XML schema

* xsd:sequence: Specifies a list of child elements. Each element can occur no, one, or many times (defined by the attribute minOccurs and maxOccurs, default is 1). The elements have to occur in the specified order. 

* xsd:*choice_': Selects one element from a list of '_alternatives*. 

* xsd:group: Groups several elements together

## Industry
 
* a variant is something a little different from others of the _same type_
* being variant is _differing from a norm or standard_
* a variant is an event that _departs from expectations_
* A *[variant](http://de.wikipedia.org/w/index.php?title=Variante&oldid=51054158)* is a differing/ deviant/ abnormal execution (in contrast to an alternative decision between two options) or different occurrences of the same product line (i.e. a product variant)

* _product variants:_ different occurrences or instantiations of a product (have a common basis and differ in specific properties, to be distinguished from versions of a product)
  * definition by [Microsoft](http://msdn.microsoft.com/en-us/library/ms962267.aspx) "A product variant is a specific item that is grouped with related variants that together form a product. Variants usually vary from each other in one or more properties. For example, a medium-sized, green shirt with a stock-keeping unit (SKU) of 14678 is one product variant of the Shirt product; together size, color, and SKU form one variant. A product variant always includes a unique identifier, such as an SKU, and a price. Each product variant is based on the same product definition."
  * [practical example](http://www.x-cart.com/xcart_manual/online/?product_options4.htm) or [another example](http://www.magnetcommerce.com/ecommerce-software-guide/3-eCommerceSoftware-ProductVariants.shtml) or [this](http://www.ekmpowershop.com/support/userguide/productvariant.asp)
* _software variants_ are product variants: share significant functionality but differ in specific features (e.g. Windows Home vs. Windows Professional)
* _[SAP variant management](http://help.sap.com/erp2005_ehp_04/helpdata/EN/ea/e9af734c7211d189520000e829fbbd/frameset.htm)_: 
  * objects (materials, equipments, or documents) are represented by Bills of Matial (BOM), SAP distinguishes ...
  * _variant BOM groups_ (that group together several BOM that represent different objects but have a high proportion of identical parts: similar document structures are grouped into a variant BOM if they mostly have identical items, e.g. if they represent different versions of the same document) 
  * and _multiple BOMs'' (''collections of alternatives_ that group together several BOMs that describe one object with different combinations of materials for different processing methods)

* _context-sensitive customization'': customizing off-the-shelf software for an enterprise's individual operations and management produces ''software variants_, e.g. [C Janiesch et al.](http://aisel.aisnet.org/acis2006/35/) propose the adaptation of software in terms of its document: "document masters" (document templates for the generation of arbitrary texts during the product development life cycle) are annotated with configuration parameters that specify how to adapt the master given a certain context, the more specialized the master the more likely it can not be reused for other scenarios
 
* _customizing documents_: [Serial letters](http://de.wikipedia.org/w/index.php?title=Serienbrief&oldid=60688077) (or form letters) are documents sent to multiple recipients, they can be considered variation of a generic (default) letter. Address, title, and parts of the content are often personalized and allow the appearance of a personal letter. Text processing systems (like MS Office) that support serial letters are based on a database and a template. The database includes variable data (names, addresses, titles), which are integrated in the template. In addition, the database can provide information to adapt the letter for a particular audience by (1) filtering the list of recipients and (2) conditionalising the content for better individualization. 

Is there a clear borderline between alternatives and variants (maybe established variants become alternatives, maybe variations are implicit choices while alternatives are explicit choices, maybe variants do not target at the same goal or purpose but are alike in substance, while alternatives can be completely different in substance but are always alike in their purpose and goal)?.

* alternative implies to _allow a choice_ (syn: alternate)
* alternative necessitates a choice between mutually exclusive possibilities: either/ or (sy: mutually exclusive)
* sometimes also refers to conventional choice (alternative rock)
* An *[alternative](http://de.wikipedia.org/w/index.php?title=Alternative&oldid=58058351)* is the decision between two or more options or the opportunity to select between two or more things. 
* The _alt_ attribute is used in HTML and XHTML documents to specify text that is to be rendered when the element to which it is applied cannot be rendered. For example, an alternative text is used as a replacement for an image, whenever the image cannot be seen. 

## Document Structures
* [abstract document class](http://java.sun.com/j2se/1.4.2/docs/api/javax/swing/text/AbstractDocument.html): An implementation of the document interface to serve as a basis for implementing various kinds of documents.

* [abstract document structures](http://www.itri.brighton.ac.uk/~Richard.Power/power03.pdf)
* [survey on document structures](http://ieeexplore.ieee.org/xpl/freeabs_all.jsp?tp=&arnumber=395773&isnumber=8972)
* [narrative](http://en.wikipedia.org/w/index.php?title=Narrative&oldid=301665679) is a story that is created in a constructive format (written, spoken, poetry, prose, images, song, theater or dance) that describes a sequence of fictional or non-fictional events. 
* [narrative structure](http://en.wikipedia.org/w/index.php?title=Narrative_structure&oldid=295652488) is generally described as the structural framework that underlies the order and manner in which a narrative is presented to a reader, listener, or viewer.
* not all separate narrative from content, see e.g. [narrative structure (language of film)](http://www.inpoint.org/pdf/LanguageofFilm01.pdf)