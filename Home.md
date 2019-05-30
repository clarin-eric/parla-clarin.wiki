# Parla-CLARIN wiki

This wiki documents how to use and contribute to the Parla-CLARIN schema for encoding parliamentary debates.

## Validating your data with the Parla-CLARIN schema

The schema for Parla-CLARIN is found in the [Schema folder](https://github.com/clarin-eric/parla-clarin/tree/master/Schema). The source TEI ODD schema was converted into several types of XML schemas:
* `tei-parla.rng`: XML schema in RelaxNG XML format
* `tei-parla.rnc`: XML schema in RelaxNG compact format
* `tei-parla.xsd`: XML schema in W3C XML schema format (also uses two auxiliary files, `dcr.tmp` and `xml.tmp`)
* `tei-parla.dtd`: XML schema in the old DTD format (does not necessarily enforce all the constraints from the RelaxNG format)

Although any of the above schemas can be used to validate your XML documents, the one that best models the TEI ODD is the RelaxNG one. 

For Unix users, `xmllint` can be used for validation, although `jing` is better for validating against RelaxNG. For Windows users, it is probably easiest to validate using the Oxygen XML editor for validation, although the command line `xmllint` can also be used. 

Here is how to use `jing` for validation under Unix, assuming you are in the `parla-clarin` directory, and your file is `Resources/test.xml`:

```
$ jing Schema/tei-parla.rng Resources/test.xml
``` 

Here is how to use `xmllint`:

```
$ xmllint --noout --schema Schema/tei-parla.xsd Resources/test.xml
```

## Changing the XML schema

For those who would like to change the proposed Parla-CLARIN XML schema, either for their own use, 
or to contribute to its development, knowledge of how a TEI ODD schema is designed is needed: 
this is further explained in Chapters 
[22 _Documentation Elements_](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/TD.html) and 
[23 _Using the TEI_](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/USE.html) of the 
[_TEI Guidelines_](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/index.html).

The official Parla-CLARIN ODD can be found, just as the derived XML schemas, in the 
[Schema folder](https://github.com/clarin-eric/parla-clarin/tree/master/Schema) under the name of `tei-parla-odd.xml`. 
Once the ODD has been modified, it needs to be converted to 
the XML schemas (formal specifications) and 
HTML (the documentation). 

The conversion is performed using the TEI XSLT Stylesheets, available at 
[GitHub](https://github.com/TEIC/Stylesheets). 
Note that it is assumed that they are cloned into the `parla-clarin/Stylesheets` folder 
(which is, however,  `.gitignore`ed).

To use the XSLT stylesheets you need the [`Saxon`](http://saxon.sourceforge.net/) program, either as a stand alone Java program, or as part of the Oxygen XML editor.
