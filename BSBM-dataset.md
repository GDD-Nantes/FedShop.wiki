# Template

A template is an intermediate representation of WatDiv configuration file.
Refer to [WatDiv Dataset Description Language Tutorial](https://dsg.uwaterloo.ca/watdiv/watdiv-schema-tutorial) to write a correct config.
Note that WatDiv is provided as is, which means there are bugs, some of which are fixed in [this version](https://github.com/mhoangvslev/watdiv).

Here is a snippet of Product configuration
```xml
#namespace	ocp=http://www.ocp.com/
#namespace	bsbm=http://www4.wiwiss.fu-berlin.de/bizer/bsbm/v01/vocabulary/
#namespace	rdfs=http://www.w3.org/2000/01/rdf-schema#
#namespace	rdf=http://www.w3.org/1999/02/22-rdf-syntax-ns#
#namespace	dc=http://purl.org/dc/elements/1.1/

// ===== ENTITIES & LITERAL PROPERTIES ===== //

// ----- Producer ----- //
<type> ocp:Producer {%producer_n}

<pgroup> 1.0
#predicate rdfs:label string
</pgroup>

<pgroup> 1.0
#predicate rdfs:comment string
</pgroup>

</type>
```