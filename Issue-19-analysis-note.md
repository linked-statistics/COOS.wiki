# Analysis note on how to articulate GSBPM and GSIM in COOS

Context : in COOS GSBPM is modelled as a SKOS taxonomy, with instances of coos:ActivityCategory, itself a subClassOf skos:Concept. In COOS, GSIM, being a data model, is captured as a set of OWL classes and properties. The question is "how to express the information that a given GSBPM subProcess *can* (but not *must*) take as an input instances of given GSIM classes" ? The difficulty is to align SKOS-world entities with OWL-world entities.

## Variant 1 : pure OWL implementation

```turtle
# declaration of a defined class under coos:SubProcess
<http://id.unece.org/def/coos/SelectSample_SubProcess> rdf:type owl:Class ;
   rdfs:subClassOf coos:SubProcess ;
   # formal equivalence with the GSBPM ActivityCategory value
   owl:equivalentClass [ rdf:type owl:Restriction ;
                         owl:onProperty dcterms:type ;
                         owl:hasValue <http://id.unece.org/activities/subProcess/4.1>
                       ] ;
   # Expression of the fact that any items in this set must have GSIM type A or B as a value for its prov:used property
   rdfs:subClassOf [
      rdf:type owl:Restriction ;
      owl:onProperty prov:used ;
      owl:allValuesFrom [
        rdf:type owl:Class ;
        owl:unionOf ( coos:A
                     coos:B
                   )
      ];              
   ]
.
```

__Advantages__:
- Formal OWL sets are defined
- The restriction is reasonable (=can be interpreted by a reasoner) and as formal as it can be

__Disadvantages__:
- This requires to write one new defined OWL classes for each GSBPM type we want to describe. Basically we are duplicating the GSBPM taxonomy as OWL classes. Note: if the GSBPM had been modelled as OWL classes (subclasses of coos:ActivityCategory) then we would not have this problem
- The expression of the constraint is "hard" (yes/no), and instances of such subProcesses with values outside of A or B would be incorrect or yield reasoning errors. In particular subProcesses could take as input something *else* than GSIM entities.

## Variant 2 : OWL implementation with an annotation

In this variant the formal equivalent is replaced by a "loose" annotation with no formal semantics.

```turtle
# declaration of a defined class under coos:SubProcess
<http://id.unece.org/def/coos/SelectSample_SubProcess> rdf:type owl:Class ;
   rdfs:subClassOf coos:SubProcess ;
   # formal equivalence with the GSBPM ActivityCategory value
   owl:equivalentClass [ rdf:type owl:Restriction ;
                         owl:onProperty dcterms:type ;
                         owl:hasValue <http://id.unece.org/activities/subProcess/4.1>
                       ] ;
   # Annotation indicating that input "includes" (but is not restricted to) those 2 classes
   coos:inputIncludes coos:A, coos:B ;
.
```

The semantics of coos:inputIncludes is inspired by schema:domainIncludes / rangeIncludes (and also dcterms:domainIncludes https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/dcam/domainIncludes).

__Advantages__:
- Formal OWL sets are defined
- The restriction is easy to assert
- The restriction is "loose" (instances of other classes are allowed)

__Disadvantages__:
- This is not OWL-reasonable
- This requires to write one new defined OWL classes for each GSBPM type we want to describe. Basically we are duplicating the GSBPM taxonomy as OWL classes. Note: if the GSBPM had been modelled as OWL classes (subclasses of coos:ActivityCategory) then we would not have this problem

## Variant 3 : SKOS implementation

In this variant the link between GSBPM and GSIM is expressed at the SKOS level, on the GSBPM concepts.


```turtle
# remember coos:ActivityCategory is subClassOf skos:Concept
<http://id.unece.org/activities/subProcess/4.1> a coos:ActivityCategory ;
    coos:inputIncludes coos:A, coos:B ;
    # coos:outputIncludes ...
```

__Advantages__:
- The restriction is easy to assert
- The restriction would be a subPropertyOf skos:mappingRelation. This would implicitely make GSIM classes instances of skos:Concept, as per the [range definition of skos:semanticRelation](https://www.w3.org/TR/2009/REC-skos-reference-20090818/#L2055), which is absolutely not a problem
- The restriction is "loose" (instances of other classes are allowed)

__Disadvantages__:
- This is not OWL-reasonable

## Variant 4 : SHACL implementation - one rule per subProcess type

```turtle
@prefix sh:      <http://www.w3.org/ns/shacl#>.
@prefix prov:    <http://www.w3.org/ns/prov#>.
@prefix coos:    <http://id.unece.org/def/coos#>.
@prefix dcterms: <http://purl.org/dc/terms/>.
@prefix myshape: <http://id.unece.org/def/coos_shapes#>.

myshape:TaskInsideSubProcess_4_1 a sh:NodeShape ;
   sh:target [
      sh:select """
         PREFIX dcterms: <http://purl.org/dc/terms/>
         PREFIX coos: <http://id.unece.org/def/coos#>
         SELECT ?this
         WHERE {
            # Any task inside a subprocess of type 4.1
            ?this a coos:Task .
            ?this (dcterms:isPartOf|^dcterms:hasPart)* ?sp_41
            ?sp_41 dcterms:type <http://id.unece.org/activities/subProcess/4.1>
         }
      """
   ] ;
   sh:property [
      # SHOULD have instances of A or B as value for prov:used
      sh:path prov:used ;
      sh:or (
         [sh:class coos:A]
         [sh:class coos:B]
      )
      # This is just a warning
      sh:severity sh:Warning ;
   ]
.
```

__Advantages__:
- This is decoupled from the actual OWL ontology and placed in another separate file
- Constraint is expressed as a Warning, not a strong Violation
- This is SHACL-interpretable and can be given to a SHACL validator (e.g. https://shacl-play.sparna.fr/play/)

__Disadvantages__:
- Requires to write a maintain one rule per subProcess type
- Link between GSBPM and GSIM is hidden in not part of the GSBPM taxonomy

## Variant 5 : SHACL implementation - one single rule

This is a combination of variants 3 and 4.

In the OWL file:

```turtle
# remember coos:ActivityCategory is subClassOf skos:Concept
<http://id.unece.org/activities/subProcess/4.1> a coos:ActivityCategory ;
    coos:inputIncludes coos:A, coos:B ;
    # coos:outputIncludes ...
```

And in the SHACL file:

```turtle
@prefix sh:      <http://www.w3.org/ns/shacl#>.
@prefix prov:    <http://www.w3.org/ns/prov#>.
@prefix coos:    <http://id.unece.org/def/coos#>.
@prefix dcterms: <http://purl.org/dc/terms/>.
@prefix myshape: <http://id.unece.org/def/coos_shapes#>.


myshape:TaskInputShape a sh:NodeShape ;
sh:targetClass coos:Task ;
sh:sparql [
   a sh:SPARQLConstraint ;
   skos:definition "Tasks SHOULD have as inputs instances of the classes indicated as coos:inputIncludes on the GSBPM type of the subProcess they belong to;" ;
   sh:message "Task input does not match the GSBPM expected types" ;
   # This is just a warning
   sh:severity sh:Warning .
  sh:select """
         PREFIX dcterms: <http://purl.org/dc/terms/>
         PREFIX coos: <http://id.unece.org/def/coos#>
         SELECT ?this
         WHERE {
            # Any task that actually belongs to a subProcess
            ?this a coos:Task .
            ?this (dcterms:isPartOf|^dcterms:hasPart)* ?subProcess
            ?subProcess dcterms:type ?gsbpmConcept .
            # the task uses input of a certain type
            ?this prov:used ?value .
            ?value rdf:type ?valueType .
            # but the subprocess to which the task belongs has a type that does not include the value type as possible input
            FILTER NOT EXISTS {
              ?gsbpmConcept coos:inputIncludes ?valueType .
            }
         }		
  """	;			
] .
```

__Advantages__:
- This is a combination of variants 3 and 4
- Link between GSBPM and GSIM is really part of the GSBPM taxonomy
- Constraint is expressed as a Warning, not a strong Violation
- This is SHACL-interpretable and can be given to a SHACL validator (e.g. https://shacl-play.sparna.fr/play/)

__Disadvantages__:
- none :-)

