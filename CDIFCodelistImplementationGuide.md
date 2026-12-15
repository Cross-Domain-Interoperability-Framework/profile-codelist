---

title: CDIF Codelist Profile Classes and Properties
date: 2026-09-26
---

# Introduction

This document describes all classes and properties for the CDIF Codelist profile, which defines how classification schemes used to populate data values are represented as SKOS ConceptSchemes in JSON-LD. The profile composes the base SKOS ConceptScheme and Concept building blocks with CDIF-specific constraints: notation (code) values and labels for all concepts. The CDIF core metadata properties of the scheme are optional here and recommended for a codelist published on its own; see [Properties shared with CDIF core](#properties-shared-with-cdif-core). If the terms in the codelist are hierarchical, both broader and narrower relations must be asserted.

The implementation uses the [SKOS (Simple Knowledge Organization System)](https://www.w3.org/TR/skos-reference/) vocabulary with JSON-LD serialisation. This profile aligns with the approach described in ['Modelling of Eurostat's Statistical Classifications in ShowVoc'](https://cros.ec.europa.eu/book-page/modeling-eurostats-statistical-classifications-showvoc).

This guide is organised by **class**: each class the profile defines gets a section, and every property the schema assigns to that class is documented under it. The authoritative source is `_sources/profiles/cdifProfile/cdifCodelist/schema.yaml` in the [metadataBuildingBlocks](https://github.com/Cross-Domain-Interoperability-Framework/metadataBuildingBlocks) register.

# Table of contents

* [Namespaces](#namespaces)
* [Classes](#classes)

  * [skos:ConceptScheme](#skosconceptscheme)
  * [CdifCodelistConcept](#cdifcodelistconcept)
  * [schema:Dataset (the catalogue record)](#schemadataset-the-catalogue-record)
* [Value types](#value-types)

  * [Object reference](#object-reference)
  * [schema:PropertyValue](#schemapropertyvalue)
* [Language tagging](#language-tagging)
* [Bidirectional hierarchy](#bidirectional-hierarchy)
* [Array convention](#array-convention)
* [SKOS properties beyond this profile](#skos-properties-beyond-this-profile)
* [Validation](#validation)

# Namespaces

[^ Back to TOC](#table-of-contents)

```json
"@context": {
  "skos": "http://www.w3.org/2004/02/skos/core#",
  "schema": "http://schema.org/",
  "dcterms": "http://purl.org/dc/terms/",
  "dcat": "http://www.w3.org/ns/dcat#"
}
```

Note that `schema` binds to `http://schema.org/` — the `http` form, not `https`. The two are different IRIs and only the `http` form is recognised here.

# Classes

[^ Back to TOC](#table-of-contents)

The profile defines three classes.

|class|`@type` token|role|
|-|-|-|
|[skos:ConceptScheme](#skosconceptscheme)|`skos:ConceptScheme`|The codelist itself. The document root.|
|[CdifCodelistConcept](#cdifcodelistconcept)|`skos:Concept`|One term or code in the codelist.|
|[schema:Dataset](#schemadataset-the-catalogue-record)|`schema:Dataset` (additionalType `dcat:CatalogRecord`)|The catalogue record that describes the codelist as CDIF metadata. The value of `schema:subjectOf`.|

Values that are structures rather than classes in their own right — object references, `schema:PropertyValue` — are described under [Value types](#value-types).

## skos:ConceptScheme

[^ Back to TOC](#table-of-contents)

The root object representing the codelist or classification scheme.

|property|cardinality|content|
|-|-|-|
|`@id`|**Required**|string (URI)|
|`skos:prefLabel`|**Required**|string, language-tagged value, or array of language-tagged values|
|`schema:identifier`|Optional (recommended)|string or `schema:PropertyValue`|
|`schema:dateModified`|Optional (recommended)|string (ISO 8601)|
|`skos:hasTopConcept`|**Required**, repeatable|`CdifCodelistConcept`, or array of them with at least one|
|`schema:license`|Optional (recommended), repeatable|array of: string, object reference, or labeled link|
|`schema:conditionsOfAccess`|Optional (recommended), repeatable|array of: string, object reference, or labeled link|
|`@context`|Optional|object|
|`@type`|**Required**, repeatable|array of string containing `skos:ConceptScheme`|
|`schema:url`|Optional (recommended)|string (URI)|
|`skos:definition`|Optional|string, language-tagged value, or array of either|
|`skos:note`|Optional|string, language-tagged value, or array of either|
|`schema:subjectOf`|Optional (recommended)|schema:Dataset|
|`skos:altLabel`|Optional|string, language-tagged value, or array of either|
|`schema:creator`|Optional, repeatable|array of person, organization or object reference; or an `@list` of them|

### Properties shared with CDIF core

`schema:identifier`, `schema:dateModified`, `schema:url`, `schema:license` or `schema:conditionsOfAccess`, and the `schema:subjectOf` catalogue record are properties of the CDIF core profile. This profile does not require them: a codelist is valid without them, which is what lets a codelist be embedded in another record, for example as the value domain of a variable.

A codelist published as a document in its own right should carry them, together with `schema:name`. Such a document composes this profile with [CDIF core](https://github.com/Cross-Domain-Interoperability-Framework/profile-core), which requires them; it then also adds `schema:Dataset` to the scheme's `@type` and declares both profiles in the catalogue record. Where a standalone codelist leaves one out, SHACL reports an Info result for each: "If the semantic resource is a stand alone object, the cdifCore properties should be specified", followed by the property that is missing.

### @context

* **Cardinality:** Optional
* **Content:** object
* **Description:** JSON-LD context declaring the `skos` namespace prefix and any additional prefixes used in concept URIs. When present it must bind `skos` to `http://www.w3.org/2004/02/skos/core#`.

### @id

* **Cardinality:** Required
* **Content:** string (URI)
* **Description:** Globally unique, resolvable URI for the concept scheme.

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string
* **Description:** Types the scheme. Must contain `skos:ConceptScheme`.

### skos:prefLabel

* **Cardinality:** Required
* **Content:** string, [language-tagged value](#language-tagging), or array of language-tagged values
* **Description:** Preferred lexical label for the concept scheme. Each language should appear at most once; two values with duplicate `@language` tags are non-conformant, and consumers may reject the document or arbitrarily pick one. Alternate labels (acronyms, spelling variants, obsolete names) belong on `skos:altLabel`, not here. See [Language tagging](#language-tagging) for the language-tagged and array forms.

### schema:identifier

* **Cardinality:** Optional (recommended)
* **Content:** string, or [schema:PropertyValue](#schemapropertyvalue)
* **Description:** Primary identifier for the codelist. A plain string when the identifier is a resolvable URI; a structured `schema:PropertyValue` when it is a scheme-qualified identifier such as a DOI. Takes precedence over the equivalent `dcterms` property from the base `skos:ConceptScheme`.

### schema:dateModified

* **Cardinality:** Optional (recommended)
* **Content:** string (ISO 8601 date)
* **Description:** Date the codelist was last modified. A value that is given must be an ISO 8601 date: YYYY, YYYY-MM, YYYY-MM-DD or a date-time.

### skos:hasTopConcept

* **Cardinality:** Required, Repeatable
* **Content:** a [CdifCodelistConcept](#cdifcodelistconcept), or an array of them with at least one
* **Description:** The top-level concepts of the scheme — those with no `skos:broader` within it. This is the root of the JSON-LD tree: every other concept is reached by traversing `skos:narrower` from here, so a concept in no `hasTopConcept` chain is unreachable in the document. Items are inline concept objects, not `@id` references.

### schema:license

* **Cardinality:** Optional (recommended), Repeatable
* **Content:** array; each item a string, an [object reference](#object-reference), or a labeled link (a `schema:CreativeWork` with a `schema:url`). Always an array, also for a single licence
* **Description:** Licence for the codelist. A standalone codelist should give at least one of `schema:license` and `schema:conditionsOfAccess`; one declaring neither still validates and gets a SHACL Info result. Takes precedence over the equivalent `dcterms` property.

### schema:conditionsOfAccess

* **Cardinality:** Optional (recommended), Repeatable
* **Content:** array; each item a string, an [object reference](#object-reference), or a labeled link (a `schema:CreativeWork` with a `schema:url`). Always an array
* **Description:** Text statement of access conditions for the codelist. See `schema:license` above for the either-or recommendation.

### schema:url

* **Cardinality:** Optional (recommended)
* **Content:** string (URI)
* **Description:** Web location of a page describing the codelist. Where there is none, use the OGC nil URI `http://www.opengis.net/def/nil/OGC/0/missing`, which is the schema's default.

### skos:definition

* **Cardinality:** Optional
* **Content:** string, [language-tagged value](#language-tagging), or array of either
* **Description:** Formal explanation of the meaning or purpose of this concept scheme.

### skos:note

* **Cardinality:** Optional
* **Content:** string, [language-tagged value](#language-tagging), or array of either
* **Description:** General note about the concept scheme.

### skos:altLabel

* **Cardinality:** Optional
* **Content:** string, [language-tagged value](#language-tagging), or array of either
* **Description:** Alternative lexical labels for the codelist: acronyms, abbreviations, spelling variants.

### schema:creator

* **Cardinality:** Optional, Repeatable
* **Content:** array of person, organization or [object reference](#object-reference), at least one; or a JSON-LD `@list` of them
* **Description:** Author or originator of the vocabulary. Always an array, also for one creator, as in CDIF core; a single agent object is not accepted. Where the order of authors matters, use `@list`, since a plain array is unordered in RDF.

### schema:subjectOf

* **Cardinality:** Optional (recommended)
* **Content:** [schema:Dataset](#schemadataset-the-catalogue-record)
* **Description:** used with schema:additionalType = dcat:CatalogRecord to specify properties of the metadata object, distinct from the resource it describes. A codelist without one declares no profile. A catalogue record that is given must meet the requirements in its section below.

## CdifCodelistConcept

[^ Back to TOC](#table-of-contents)

A SKOS Concept constrained for CDIF codelist use: one term, category or code in the scheme. Because JSON-LD is open-world, any other SKOS property may also be included — see [SKOS properties beyond this profile](#skos-properties-beyond-this-profile).

|property|cardinality|content|
|-|-|-|
|`@id`|**Required**|string (URI)|
|`@type`|**Required**, repeatable|array of string containing `skos:Concept`|
|`skos:inScheme`|**Required**|object reference, or array of object reference|
|`skos:prefLabel`|**Required**|string, language-tagged value, or array of language-tagged values|
|`skos:notation`|**Required**|string|
|`skos:definition`|Optional (recommended)|string, language-tagged value, or array of either|
|`skos:narrower`|Optional, repeatable|`CdifCodelistConcept` or object reference, or array of either|
|`skos:broader`|Required if this concept is a `skos:narrower` value; repeatable|object reference, or array of object reference|
|`skos:altLabel`|Optional|string, language-tagged value, or array of either|
|`skos:note`|Optional|string, language-tagged value, or array of either|
|`skos:topConceptOf`|Optional|object reference, or array of object reference|

Every concept must be typed `skos:Concept`, as the scheme is typed `skos:ConceptScheme`. The main SHACL concept rules (IRI `@id`, `skos:inScheme`, `skos:notation`, `skos:prefLabel`) apply by position, to every value of `skos:hasTopConcept` or `skos:narrower`, whatever its type; the type brings a concept under the few shapes that target `skos:Concept` (prefLabel datatype and one-per-language, no reflexive `skos:broader`), and a top concept must carry it.

### @id

* **Cardinality:** Required
* **Content:** string (URI)
* **Description:** Globally unique, resolvable URI for this concept.

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string, at least one, containing `skos:Concept`
* **Description:** Types the concept. Must contain `skos:Concept`.

### skos:inScheme

* **Cardinality:** Required
* **Content:** [object reference](#object-reference), or array of object references
* **Description:** The concept scheme(s) this concept belongs to. One value or an array; each is a sealed reference, `{"@id": "scheme-uri"}` and nothing else. A bare string or an inline scheme object is not accepted.

### skos:prefLabel

* **Cardinality:** Required
* **Content:** string, [language-tagged value](#language-tagging), or array of language-tagged values
* **Description:** Preferred lexical label for this concept. At most one per language, enforced in SHACL by `sh:uniqueLang`. Alternate labels go on `skos:altLabel`. See [Language tagging](#language-tagging).

### skos:notation

* **Cardinality:** Required
* **Content:** string
* **Description:** Classification code for this concept within a scheme.

### skos:definition

* **Cardinality:** Optional
* **Content:** string, [language-tagged value](#language-tagging), or array of either
* **Description:** Formal definition of this concept. Optional here, although the Concept Scheme profile requires it. Note that the canonical `skosProperties/skosConcept` building block *does* require `skos:definition` and `skos:inScheme` on a Concept, so a concept validating here will not necessarily validate against that block. SHACL reports an Info result for a codelist concept with no definition.

### skos:narrower

* **Cardinality:** Optional, Repeatable
* **Content:** [CdifCodelistConcept](#cdifcodelistconcept) or [object reference](#object-reference), or an array of either
* **Description:** Narrower (child) concepts. Items are either full inline concept objects — which is how the JSON tree is built — or `{"@id": "child-uri"}` references. **An inline child must itself declare `skos:broader`**; the schema enforces this on the inline branch. See [Bidirectional hierarchy](#bidirectional-hierarchy).

### skos:broader

* **Cardinality:** Required if this concept appears as a `skos:narrower` value; Repeatable
* **Content:** [object reference](#object-reference), or array of object references
* **Description:** Broader (parent) concepts, as sealed `{"@id": "parent-concept-uri"}` references. Any concept that is the target of another concept's `skos:narrower` must point back. Top concepts should **not** carry `skos:broader` within the scheme. See [Bidirectional hierarchy](#bidirectional-hierarchy).

### skos:altLabel

* **Cardinality:** Optional
* **Content:** string, [language-tagged value](#language-tagging), or array of either
* **Description:** Alternative lexical labels: acronyms, abbreviations, spelling variants.

### skos:note

* **Cardinality:** Optional
* **Content:** string, [language-tagged value](#language-tagging), or array of either
* **Description:** General note about this concept.

### skos:topConceptOf

* **Cardinality:** Optional
* **Content:** [object reference](#object-reference), or array of object references
* **Description:** The concept scheme(s) for which this is a top concept, the inverse of `skos:hasTopConcept`.

## schema:Dataset (the catalogue record)

[^ Back to TOC](#table-of-contents)

The value of [`schema:subjectOf`](#schemasubjectof): a catalogue record describing the codelist as CDIF-conformant metadata. This is where profile conformance is declared. The record itself is optional; the cardinalities below apply to a record that is given. The record is typed `schema:Dataset` and marked as a catalogue record through `schema:additionalType`. There is no class named `dcat:CatalogRecord` — `dcat:CatalogRecord` is an `schema:additionalType` value on the `Dataset` node that documents the metadata record itself.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string containing `schema:Dataset`|
|`schema:additionalType`|**Required**, repeatable|array containing `{"@id": "dcat:CatalogRecord"}`|
|`dcterms:conformsTo`|**Required**, repeatable|array containing `{"@id": "https://w3id.org/cdif/codelist/2.0"}`|
|`@id`|Optional|string|
|`schema:about`|Optional|object reference|

```json
"schema:subjectOf": {
  "@id": "https://example.org/vocab/myCodelist/record",
  "@type": ["schema:Dataset"],
  "schema:additionalType": [{"@id": "dcat:CatalogRecord"}],
  "dcterms:conformsTo": [{"@id": "https://w3id.org/cdif/codelist/2.0"}],
  "schema:about": {"@id": "https://example.org/vocab/myCodelist"}
}
```

### schema:additionalType

* **Cardinality:** Required, Repeatable
* **Content:** array of [object reference](#object-reference), at least one
* **Description:** schema.org property used to assign other type names or identifiers to extend the rdf @type for semantic purposes, without adding property requirements on the object from those types

### dcterms:conformsTo

* **Cardinality:** Required, Repeatable
* **Content:** array of [object reference](#object-reference), at least one
* **Description:** Must contain `{"@id": "https://w3id.org/cdif/codelist/2.0"}`. This is the record's claim to conform to this profile. Each item is a sealed `{@id}` reference; a bare string is not accepted.

### schema:about

* **Cardinality:** Optional
* **Content:** [object reference](#object-reference)
* **Description:** an object reference to the JSON object/graph node that a subjectOf.Dataset\[additionalProperty = dcat:CatalogRecord] describes

The record's `@type` is required and must contain `schema:Dataset`. Its `@id` is optional, and is distinct from the codelist's own `@id` — the record and the thing it describes are different resources.

# Value types

[^ Back to TOC](#table-of-contents)

## Object reference

[^ Back to TOC](#table-of-contents)

A reference to another node by its `@id`. Throughout this profile these are **sealed**: `@id` is required and no other property is permitted.

```json
{"@id": "https://w3id.org/isample/vocabulary/sampledfeature/anysampledfeature"}
```

## schema:PropertyValue

[^ Back to TOC](#table-of-contents)

The structured form of [`schema:identifier`](#schemaidentifier), for identifiers that are not simple resolvable URIs.

```json
{
  "@type": ["schema:PropertyValue"],
  "schema:propertyID": {"@id": "https://registry.identifiers.org/registry/doi"},
  "schema:value": "10.5683/SP2/TTJNIU",
  "schema:url": "https://doi.org/10.5683/SP2/TTJNIU"
}
```

# Language tagging

[^ Back to TOC](#table-of-contents)

`skos:prefLabel`, on the scheme and on each concept, accepts a plain string, a single language-tagged value, or an array of language-tagged values. A language-tagged value is a JSON-LD value object:

```json
{"@value": "Material", "@language": "en"}
```

* `@value` — **Required**. string; the text of the label.
* `@language` — **Required**. string; a BCP 47 language tag (e.g. en, en-GB, zh-Hant-TW) matching `^[A-Za-z]{2,3}(-[A-Za-z0-9]{1,8})*$`.

No other keys are allowed. The array form accepts **only** language-tagged values: a single bare string is valid on its own, but a plain string mixed into an array of labels is not. Each language should appear at most once. A multilingual codelist supplies an array with one language-tagged value per language; a label with no language tag is written as a plain string.

`skos:definition`, `skos:note` and `skos:altLabel`, on the scheme and on concepts, accept a plain string, a language-tagged value, or an array that may mix the two.

# Bidirectional hierarchy

[^ Back to TOC](#table-of-contents)

CDIF codelists require concept hierarchies to be expressed in both directions:

* **`skos:narrower`** is needed because the JSON-LD tree is rooted at `skos:hasTopConcept`. Without `skos:narrower`, child concepts cannot be reached by traversing the JSON document from the root.
* **`skos:broader`** is needed for upward navigation and for display trees in vocabulary browsers and classification tools.

Any concept that appears as a value of `skos:narrower` **must** also declare `skos:broader` pointing back to its parent. Top concepts (those in `skos:hasTopConcept`) should **not** have `skos:broader` within the scheme.

```json
{
  "@id": "sf:anysampledfeature",
  "@type": ["skos:Concept"],
  "skos:prefLabel": "Any sampled feature",
  "skos:notation": "anysampledfeature",
  "skos:definition": "Top concept",
  "skos:inScheme": [{"@id": "sf:sampledfeaturevocabulary"}],
  "skos:narrower": [
    {
      "@id": "sf:earthmaterial",
      "@type": ["skos:Concept"],
      "skos:prefLabel": "Natural Solid Material",
      "skos:notation": "earthmaterial",
      "skos:definition": "A naturally occurring solid material.",
      "skos:inScheme": [{"@id": "sf:sampledfeaturevocabulary"}],
      "skos:broader": [{"@id": "sf:anysampledfeature"}]
    }
  ]
}
```

# Array convention

[^ Back to TOC](#table-of-contents)

Unlike other CDIF profiles, the Codelist profile does **not** require every repeatable property to be serialised as an array. This recognises standard SKOS practice, which allows either a single value or an array for literal values.

Which forms a property accepts is set per property, and the [class tables](#classes) above are authoritative. Every repeatable property of the scheme or of a concept (`skos:hasTopConcept`, `skos:inScheme`, `skos:narrower`, `skos:broader`, the labels and notes) takes a single value or an array. `schema:license` and `schema:conditionsOfAccess` are always arrays, and `schema:creator` is an array or an `@list`. `skos:notation` is a single string, and the catalogue record's `schema:additionalType` and `dcterms:conformsTo` are always arrays.

Consumers should test whether a value is a scalar or an array before iterating.

# SKOS properties beyond this profile

[^ Back to TOC](#table-of-contents)

JSON-LD validation here is open-world: properties the profile does not declare, such as `skos:related` or `skos:exactMatch`, are permitted and are not rejected. No cardinality or content rule applies to them, and neither the JSON Schema nor the SHACL shapes check them. Use them where they help.

# Validation

[^ Back to TOC](#table-of-contents)

* **JSON Schema** validates structure: the scheme's required properties (`@id`, `@type`, `skos:prefLabel`, `skos:hasTopConcept`); each concept's required properties (`@id`, `@type`, `skos:inScheme`, `skos:prefLabel`, `skos:notation`); the required properties of a catalogue record that is given; and bidirectional hierarchy, in that an inline `skos:narrower` concept must declare `skos:broader`.
* **SHACL** validates RDF constraints. On the scheme: an IRI `@id`, at most one `schema:dateModified` and that one matching an ISO 8601 date pattern, and at least one `skos:hasTopConcept` typed `skos:Concept`. A standalone scheme that lacks a CDIF core property (`schema:name`, `schema:identifier`, `schema:dateModified`, `schema:subjectOf`, a licence or access conditions, a `schema:url` or a distribution) gets an Info result for each, never a Violation. On each concept reached by `skos:hasTopConcept` or `skos:narrower`: an IRI `@id`, `skos:inScheme` with `sh:class skos:ConceptScheme`, a string `skos:notation`, `skos:prefLabel`, and (`CDIFCodelistNarrowerBroaderShape`) a `skos:broader` back to its parent for a `skos:narrower` value; `sh:class skos:Concept` on `skos:broader` is only a Warning. On anything typed `skos:Concept`: `skos:prefLabel` as a string or language-tagged string, `sh:uniqueLang`, and no reflexive `skos:broader`. A catalogue record that omits `codelist/2.0` is a Violation, and a concept with no `skos:definition` gets an Info result.

The two layers do not check the same things, and neither is a superset of the other. A document that passes JSON Schema can still fail SHACL — most commonly on `sh:uniqueLang`, which JSON Schema cannot express.

