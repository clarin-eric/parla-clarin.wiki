# Parla-CLARIN wiki

This wiki documents how to use and contribute to the Parla-CLARIN schema for encoding parliamentary debates. For background see the [CLARIN ParlaFormat workshop](https://www.clarin.eu/blog/clarin-parlaformat-workshop) and esp. its [presentation slides](https://www.clarin.eu/event/2019/parlaformat-workshop).

## Validating your data with the Parla-CLARIN XML schema

The XML schema for Parla-CLARIN is found in the [Schema directory](https://github.com/clarin-eric/parla-clarin/tree/master/Schema). The source TEI ODD schema was converted into several types of XML schemas, which can be used for falidation of the XML parliamentary documents:
* `tei-parla.rng`: XML schema in RelaxNG XML syntax
* `tei-parla.rnc`: XML schema in RelaxNG compact syntax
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
[Schema directory](https://github.com/clarin-eric/parla-clarin/tree/master/Schema) under the name of `tei-parla-odd.xml`. 
Once the ODD has been modified, it needs to be converted to the XML schemas (formal specifications) and 
HTML (the documentation). 

The conversion is performed using the TEI XSLT Stylesheets, available at 
[GitHub](https://github.com/TEIC/Stylesheets). 
Note that it is assumed that they are cloned into the `parla-clarin/Stylesheets` directory
(which is, however,  `.gitignore`ed). Note also that the `bin/` directory contains a [`Makefile`](https://github.com/clarin-eric/parla-clarin/blob/master/bin/Makefile) that implements the conversion to the schemas and HTML on a particular Linux enviroment.

To use the XSLT stylesheets you need the [`Saxon`](http://saxon.sourceforge.net/) program, either as a stand alone Java program, or as part of the Oxygen XML editor. 

### Generating the schemas

Assuming you are in the `parla-clarin/bin` directory and the TEI Stylesheets have been cloned into the `Stylesheets` directory, then the conversion to the various XML schema formats is performed (in Unix) by convenience shell programs tha call the appropriate XSLT stylesheets:

```
$ Stylesheets/bin/teitorelaxng ../Schema/tei-parla-odd.xml ../Schema/tei-parla.rng
$ Stylesheets/bin/teitornc     ../Schema/tei-parla-odd.xml ../Schema/tei-parla.rnc
$ Stylesheets/bin/teitoxsd     ../Schema/tei-parla-odd.xml ../Schema/tei-parla.xsd
$ Stylesheets/bin/teitodtd     ../Schema/tei-parla-odd.xml ../Schema/tei-parla.dtd
```

### Generating the documentation

The Parla-CLARIN TEI ODD also contains the documentation of the schema, which can be converted to HTML using the TEI Stylsheets. The Stylesheets allow for parametrisation of conversions by specifying a project-specific profile, which is in our case located in the `bin/profile` directory. 

Assuming you are in the `parla-clarin/bin` directory and the TEI Stylesheets have been cloned into the `Stylesheets` directory, and that the output HTML is to be stored in the `parla-clarin/docs/index.html` file, then (on Linux) the conversion is invoked as follows:

```
$ Stylesheets/bin/teitohtml --profiledir=/absolutepath/para-clarin/bin --profile=profile --odd ../Schema/tei-parla-odd.xml ../docs/index.html
```
The above means that we call the `teitohtml` script of the TEI Stylesheets (which then invokes the appropriate XSLT), that the profile directory is in the `para-clarin/bin` and is called, simply `profile`, that we are processing and `odd` document (rather than just any TEI document, as the ODD has some special characteristics, in particular that we want to generate the documentation of all the defined elements, classes, and attributes), and that the input is out Parla-CLARIN TEI ODD, and the output should go to `para-clarin/docs/index.html` (where GitHub finds it and displays it on https://clarin-eric.github.io/parla-clarin/).

## To Do
- [x] Prepare Wiki
- [ ] Prepare initial test XML
- [ ] Limit schema, i.e. get rid of elements that we definitelly won't use
- [ ] Take into account comments by Piotr Banski
- [ ] Make TEI according to AKN
- [ ] Make AKN2TEI conversion
- [ ] Make siParl 1.2 to Parla-CLARIN conversion
- [ ] Collect samples from others
- [ ] Write documentation