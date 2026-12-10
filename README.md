# OpenEDI Specification

**Version 3.0.0** | Last updated 2026-12-10 | Licensed under the [MIT License](LICENSE)

The same guide is published at [edifabric.com/docs/getting-started/openedi-format.html](https://www.edifabric.com/docs/getting-started/openedi-format.html).

OpenEDI is how ediFabric describes an EDI transaction: which loops, segments and data elements it has, in what order, which are required, how long each value can be, which codes it can have, and the rules between them. It is written as an OpenAPI 3 document, the same JSON (or YAML) that describes REST APIs, with a few `x-openedi-` extensions for what EDI needs on top.

One OpenEDI file drives every ediFabric product. ediFabric Native and ediFabric Cloud parse, validate and build EDI with it, the EDI Spec Builder edits it, the EDI Spec Library publishes the standard transactions in it, and ediFabric .NET gets its C# templates generated from it.

This document teaches the format from the ground up, one item at a time, each with an example you can copy. If you are new to OpenEDI, read it in order: it starts with a whole file, then goes down from the transaction to its loops, segments, data elements and codes, and ends with the rules that tie them together. If you already know the format, the table of contents takes you straight to an item.

## Table of contents

- [What OpenEDI is](#what-openedi-is)
- [A first OpenEDI file](#a-first-openedi-file)
- [The OpenAPI document](#the-openapi-document)
  - [References between schemas](#references-between-schemas)
  - [What each item can contain](#what-each-item-can-contain)
  - [Schema and property names](#schema-and-property-names)
  - [Several transactions in one file](#several-transactions-in-one-file)
  - [Case sensitivity](#case-sensitivity)
- [The transaction](#the-transaction)
  - [Position](#position)
  - [Usage](#usage)
  - [Repeats](#repeats)
- [Loops](#loops)
  - [Numbered loops](#numbered-loops)
- [Groups](#groups)
- [Segments](#segments)
  - [Telling segments apart](#telling-segments-apart)
- [Composite data elements](#composite-data-elements)
- [Data elements](#data-elements)
  - [Data types](#data-types)
  - [Lengths](#lengths)
  - [Usage and repeats](#usage-and-repeats)
- [Code lists](#code-lists)
  - [A code list for each place](#a-code-list-for-each-place)
  - [Code lists without codes](#code-lists-without-codes)
- [Syntax notes](#syntax-notes)
- [Situational notes](#situational-notes)
- [Rules](#rules)
  - [Rule properties](#rule-properties)
  - [Paths](#paths)
  - [Expressions](#expressions)
  - [Built-in rules](#built-in-rules)
- [Custom JSON properties](#custom-json-properties)
- [OpenEDI and C# templates](#openedi-and-c-templates)
- [Where to get OpenEDI files](#where-to-get-openedi-files)
- [Changes from version 2.0.0](#changes-from-version-200)

## What OpenEDI is

Every EDI transaction comes with an implementation guide: a document, usually a PDF, with a table of the segments and loops of the transaction, a table of the data elements of each segment, the code lists, and notes on when something is required. Guides are written for people. A program can't read them, so every EDI tool has had its own private way of storing what a guide says.

OpenAPI already has a widely supported, machine-readable way to describe data: the [Schema Object](https://spec.openapis.org/oas/v3.0.3#schema-object). OpenEDI writes each part of a guide as a schema:

| Part of the guide | In OpenEDI |
|---|---|
| The transaction, such as the 850 purchase order | A schema with `x-openedi-message-id` |
| A loop, such as the N1 loop | A schema with `x-openedi-loop-id` |
| A segment, such as BEG | A schema with `x-openedi-segment-id` |
| A composite data element, such as C040 | A schema with `x-openedi-composite-id` |
| A simple data element, such as BEG03 | A property with `x-openedi-element-id` |
| A code list, such as the codes of element 353 | A schema with `enum` |
| The order, usage and repeats | The order of the properties, `required`, and arrays with `maxItems` |
| Lengths and data types | `minLength`, `maxLength` and `format` |
| Syntax notes and situational notes | `x-openedi-syntax` and `x-openedi-situational` |
| Balancing and other rules | `x-openedi-rules` |

Because an OpenEDI file is a valid OpenAPI document, any OpenAPI tool can open it, show it or generate classes from it, and the EDI stays exactly as the guide describes it. To see a complete one, open the [HIPAA 837P in the EDI Spec Library](https://www.edifabric.com/specs/x12/hipaa/005010/837p.html).

## A first OpenEDI file

Before looking at each item, here is a whole OpenEDI file. It describes a small X12 850 purchase order: the ST and SE envelope segments, a BEG segment, and a loop of N1 segments for the parties. A real 850 has many more segments, but nothing in it works differently from what is here.

```json
{
  "openapi": "3.0.1",
  "info": { "title": "Acme purchase order", "version": "1" },
  "paths": { },
  "components": {
    "schemas": {
      "TS850": {
        "type": "object",
        "required": [ "BEG" ],
        "properties": {
          "ST": { "$ref": "#/components/schemas/ST" },
          "BEG": { "$ref": "#/components/schemas/BEG" },
          "N1Loop": {
            "type": "array",
            "maxItems": 200,
            "items": { "$ref": "#/components/schemas/Loop_N1_850" }
          },
          "SE": { "$ref": "#/components/schemas/SE" }
        },
        "x-openedi-message-id": "850",
        "x-openedi-message-standard": "X12",
        "x-openedi-message-version": "004010"
      },
      "ST": {
        "type": "object",
        "required": [ "TransactionSetIdentifierCode_01", "TransactionSetControlNumber_02" ],
        "properties": {
          "TransactionSetIdentifierCode_01": {
            "type": "string", "format": "X12_AN", "minLength": 3, "maxLength": 3,
            "x-openedi-element-id": "143"
          },
          "TransactionSetControlNumber_02": {
            "type": "string", "format": "X12_AN", "minLength": 4, "maxLength": 9,
            "x-openedi-element-id": "329"
          }
        },
        "x-openedi-segment-id": "ST"
      },
      "BEG": {
        "type": "object",
        "required": [ "TransactionSetPurposeCode_01", "PurchaseOrderTypeCode_02", "PurchaseOrderNumber_03", "Date_05" ],
        "properties": {
          "TransactionSetPurposeCode_01": {
            "type": "string",
            "allOf": [ { "$ref": "#/components/schemas/X12_ID_353" } ],
            "x-openedi-element-id": "353"
          },
          "PurchaseOrderTypeCode_02": {
            "type": "string",
            "allOf": [ { "$ref": "#/components/schemas/X12_ID_92" } ],
            "x-openedi-element-id": "92"
          },
          "PurchaseOrderNumber_03": {
            "type": "string", "format": "X12_AN", "minLength": 1, "maxLength": 22,
            "x-openedi-element-id": "324"
          },
          "ReleaseNumber_04": {
            "type": "string", "format": "X12_AN", "minLength": 1, "maxLength": 30,
            "x-openedi-element-id": "328"
          },
          "Date_05": {
            "type": "string", "format": "X12_DT", "minLength": 8, "maxLength": 8,
            "x-openedi-element-id": "373"
          }
        },
        "x-openedi-segment-id": "BEG"
      },
      "Loop_N1_850": {
        "type": "object",
        "required": [ "N1" ],
        "properties": {
          "N1": { "$ref": "#/components/schemas/N1" }
        },
        "x-openedi-loop-id": "N1"
      },
      "N1": {
        "type": "object",
        "required": [ "EntityIdentifierCode_01" ],
        "properties": {
          "EntityIdentifierCode_01": {
            "type": "string",
            "allOf": [ { "$ref": "#/components/schemas/X12_ID_98" } ],
            "x-openedi-element-id": "98"
          },
          "Name_02": {
            "type": "string", "format": "X12_AN", "minLength": 1, "maxLength": 60,
            "x-openedi-element-id": "93"
          }
        },
        "x-openedi-segment-id": "N1"
      },
      "SE": {
        "type": "object",
        "required": [ "NumberofIncludedSegments_01", "TransactionSetControlNumber_02" ],
        "properties": {
          "NumberofIncludedSegments_01": {
            "type": "string", "format": "X12_N0", "minLength": 1, "maxLength": 10,
            "x-openedi-element-id": "96"
          },
          "TransactionSetControlNumber_02": {
            "type": "string", "format": "X12_AN", "minLength": 4, "maxLength": 9,
            "x-openedi-element-id": "329"
          }
        },
        "x-openedi-segment-id": "SE"
      },
      "X12_ID_353": { "type": "string", "format": "X12_ID_353", "enum": [ "00", "01", "05" ] },
      "X12_ID_92": { "type": "string", "format": "X12_ID_92", "enum": [ "NE", "SA" ] },
      "X12_ID_98": { "type": "string", "format": "X12_ID_98", "enum": [ "BT", "ST", "VN" ] }
    }
  }
}
```

Read it from the top down:

- **TS850** is the transaction. Its `x-openedi-message-` extensions say it is the X12 850 of version 004010. Its properties are the segments and loops of the transaction, in the order they appear in the EDI.
- **ST**, **BEG**, **N1** and **SE** are segments. Each has `x-openedi-segment-id`, and its properties are its data elements, in order: `PurchaseOrderNumber_03` is BEG03.
- **Loop_N1_850** is a loop. `N1Loop` in the transaction is an array of it, so the loop repeats, up to 200 times.
- **X12_ID_353**, **X12_ID_92** and **X12_ID_98** are code lists. BEG01 refers to X12_ID_353, so 00, 01 and 05 are the only codes it can have.

This EDI is valid against it:

```plaintext
ST*850*0001~
BEG*00*SA*PO-1001**20261209~
N1*BT*ACME STORES~
N1*ST*ACME WAREHOUSE 4~
SE*5*0001~
```

The sections below take each of these items in turn, and then add what the example leaves out: groups, code lists without codes, syntax and situational notes, rules and custom properties.

## The OpenAPI document

An OpenEDI file is an OpenAPI 3.0 document, in JSON or YAML. ediFabric reads one part of it, `components.schemas`, where every transaction, loop, segment, composite and code list is a schema. Everything else is ignored, so you can fill `info` with your own title, version and description, and leave `paths` empty:

```json
{
  "openapi": "3.0.1",
  "info": {
    "title": "Acme purchase order",
    "version": "1",
    "description": "The 850 Acme sends us, from their implementation guide of March 2026."
  },
  "paths": { },
  "components": {
    "schemas": {
      "TS850": { },
      "BEG": { }
    }
  }
}
```

### References between schemas

A schema never contains another schema inline. A transaction refers to its segments and loops, a loop to its segments, and a segment to its composites and code lists, always with a [Reference Object](https://spec.openapis.org/oas/v3.0.3#reference-object), `$ref`:

```json
"BEG": { "$ref": "#/components/schemas/BEG" }
```

That lets one schema be used in many places. The N1 segment of the 850 is used by the N1 loop in the heading and by the N1 loop of each line item, and it is written once.

### What each item can contain

Each kind of item can refer only to certain others:

| Item | Can contain |
|---|---|
| The transaction | Loops, groups and segments |
| A loop | Segments, loops and groups, starting with a segment |
| A group | Either loops or segments, but not both, and no groups |
| A segment | Composite and simple data elements |
| A composite data element | Simple data elements |
| A simple data element | Nothing |

HL7 and NCPDP have two exceptions, which come from their standards: a composite can contain composites, as an HL7 component has sub-components, and in HL7 a group can contain loops, segments and groups together. The EDI Spec Builder checks these as you edit.

### Schema and property names

The names are yours to choose. The schema names, such as `TS850` or `Loop_N1_850`, only connect a `$ref` to its schema. The property names, such as `BEG`, `N1Loop` and `PurchaseOrderNumber_03`, are the names the JSON of a transaction has when ediFabric Native or Cloud parse EDI into JSON, and the names of the C# properties ediFabric .NET generates. What makes a schema a transaction, a loop or a segment is its extension, not its name.

The specs in the EDI Spec Library follow a convention you can copy: a transaction is `TS` and its ID, a loop is `Loop_` and its ID, a data element is its name and its position, such as `Date_05`, and a code list is the standard, `ID` and the element ID, such as `X12_ID_353`.

### Several transactions in one file

A file can describe several transactions, such as the 850 and the 855 of one trading partner. They share the schemas they have in common. When two transactions in a file have the same ID, such as the 837P and the 837I, which are both 837, each needs `x-openedi-message-version` to tell them apart.

### Case sensitivity

The values of the extensions are case-sensitive. IDs, standards, versions, codes and the letters of syntax and situational notes are upper case, as the guide writes them, and the group types are written exactly as `anyOf`, `oneOf` and `seqOf`.

## The transaction

The transaction, or message, is the schema at the top: everything between ST and SE in X12, or UNH and UNT in EDIFACT. Three extensions say which transaction it is:

| Extension | Value | Required |
|---|---|---|
| `x-openedi-message-id` | The transaction set ID, as the standard writes it: `850` in X12, `ORDERS` in EDIFACT. | Yes |
| `x-openedi-message-standard` | The standard: `X12` (HIPAA included), `EDIFACT` (EANCOM and IATA included), `HL7`, `SCRIPT` or `TELCO` for NCPDP, or `VDA`. | Yes |
| `x-openedi-message-version` | The version and release, such as `004010`, `005010X222A1` or `D96A`. | When two transactions in the file have the same ID |

```json
"TS837P": {
  "type": "object",
  "properties": { },
  "x-openedi-message-id": "837",
  "x-openedi-message-standard": "X12",
  "x-openedi-message-version": "005010X222A1"
}
```

Write the version whenever you know it, even when the file has one transaction. ediFabric Native picks the model for a transaction by its ID and version, and HIPAA versions such as `005010X222A1` are how the 837P is told apart from the 837I.

The properties of the transaction are its segments and loops. Three things about them come from the guide's table of segments: their order, whether they are required, and how many times they repeat.

### Position

The position of a segment or a loop is its place in the list of properties. The first property is the first segment after ST in the EDI, the next is the one after it, and so on. ST is written first and SE last, like any other segment:

```json
"properties": {
  "ST":   { "$ref": "#/components/schemas/ST" },
  "BEG":  { "$ref": "#/components/schemas/BEG" },
  "CUR":  { "$ref": "#/components/schemas/CUR" },
  "REF":  { "type": "array", "items": { "$ref": "#/components/schemas/REF" } },
  "N1Loop": { "type": "array", "maxItems": 200, "items": { "$ref": "#/components/schemas/Loop_N1_850" } },
  "PO1Loop": { "type": "array", "maxItems": 100000, "items": { "$ref": "#/components/schemas/Loop_PO1_850" } },
  "SE":   { "$ref": "#/components/schemas/SE" }
}
```

The guide numbers its positions, such as 0100, 0200 and 0300. OpenEDI doesn't need the numbers, only the order. When the guide puts two items at the same position, see [Groups](#groups).

### Usage

A segment or loop the guide marks as mandatory (M, or Required in a HIPAA guide) goes in `required`, by its property name. One that is optional, or situational, doesn't:

```json
"TS850": {
  "type": "object",
  "required": [ "BEG", "PO1Loop" ],
  "properties": { }
}
```

ST and SE needn't be listed: they are always required. A required loop must appear at least once, and within it, its own `required` applies.

### Repeats

A segment or loop that appears at most once is a single reference. One that can repeat is an `array` of references, with the limits of the guide in `minItems` and `maxItems`. Without `maxItems`, it can repeat any number of times, which is what a guide means by >1:

```json
"CUR": { "$ref": "#/components/schemas/CUR" },
"PER": {
  "type": "array",
  "maxItems": 3,
  "items": { "$ref": "#/components/schemas/PER" }
},
"REF": {
  "type": "array",
  "items": { "$ref": "#/components/schemas/REF" }
},
"N9Loop": {
  "type": "array",
  "minItems": 2,
  "maxItems": 1000,
  "items": { "$ref": "#/components/schemas/Loop_N9_850" }
}
```

Here CUR appears at most once, PER up to three times, REF any number of times, and the N9 loop between two and 1,000 times. `description` can go on any property, to say what it is, as the guide does:

```json
"CUR": { "$ref": "#/components/schemas/CUR", "description": "Currency" }
```

Descriptions are for people: ediFabric shows them in the EDI Spec Library and the Spec Builder, and doesn't check anything with them.

## Loops

A loop is a group of segments that repeats together, such as the N1 loop of an 850, which holds a party's name (N1), address (N3, N4) and contacts (PER). In OpenEDI a loop is a schema with `x-openedi-loop-id`, and its properties are its segments, and the loops inside it, in order:

```json
"Loop_N1_850": {
  "type": "object",
  "required": [ "N1" ],
  "properties": {
    "N1": { "$ref": "#/components/schemas/N1", "description": "Name" },
    "N2": { "type": "array", "maxItems": 2, "items": { "$ref": "#/components/schemas/N2" } },
    "N3": { "type": "array", "maxItems": 2, "items": { "$ref": "#/components/schemas/N3" } },
    "N4": { "type": "array", "items": { "$ref": "#/components/schemas/N4" } },
    "PER": { "type": "array", "items": { "$ref": "#/components/schemas/PER" } }
  },
  "x-openedi-loop-id": "N1"
}
```

The loop ID is the ID the guide gives the loop. In most X12 guides that is the ID of its first segment, such as `N1` or `PO1`. HIPAA guides number their loops, such as `2000A` or `2300`.

The first property of a loop is the segment that starts it. When ediFabric reads that segment, it knows a new occurrence of the loop has begun, so the first segment should be required. Position, usage and repeats work inside a loop exactly as they do in the transaction, and a loop can contain other loops, as the 2000A loop of an 837P contains the 2010AA loop.

### Numbered loops

Some loops number their occurrences, such as the LX segment that starts the 2400 service line loop of an 837P: the first service line is LX*1, the next LX*2, and so on. `x-openedi-loop-seq` on the loop asks ediFabric to check that numbering. Its value is the position, from 1, of the segment whose first data element holds the number:

```json
"Loop_2400_837P": {
  "type": "object",
  "required": [ "LX_ServiceLineNumber", "SV1_ProfessionalService" ],
  "properties": {
    "LX_ServiceLineNumber": { "$ref": "#/components/schemas/LX_ServiceLineNumber" },
    "SV1_ProfessionalService": { "$ref": "#/components/schemas/SV1_ProfessionalService" }
  },
  "x-openedi-loop-id": "2400",
  "x-openedi-loop-seq": 1
}
```

Here LX is the first property, so the value is 1, and LX01 must be 1, 2, 3 and so on across the loop's occurrences. When the numbers don't start at 1, `x-openedi-loop-seq-offset` says where they start after: with an offset of 1, the first is 2.

```json
"x-openedi-loop-seq": 1,
"x-openedi-loop-seq-offset": 1
```

Without `x-openedi-loop-seq-offset`, the numbers start at 1.

## Groups

A guide sometimes puts two or more items at the same position. The 837P has the 1000A loop (the submitter) and the 1000B loop (the receiver) both at position 0200, and either can come first. A transaction's list of properties can't say that, as it puts everything in one order, so the items at the same position go into a group: a schema of their own, with `x-openedi-group-type`.

```json
"AllNM1": { "$ref": "#/components/schemas/All_NM1_837P" }
```

The group is a property of the transaction, at the position the guide gives its items, and the group schema lists them:

```json
"All_NM1_837P": {
  "type": "object",
  "required": [ "Loop1000A", "Loop1000B" ],
  "properties": {
    "Loop1000A": { "$ref": "#/components/schemas/Loop_1000A_837P" },
    "Loop1000B": { "$ref": "#/components/schemas/Loop_1000B_837P" }
  },
  "x-openedi-group-type": "anyOf"
}
```

The group type says how its items can appear:

| x-openedi-group-type | Meaning |
|---|---|
| `anyOf` | The items can appear in any order. Each keeps its own usage and repeats, so above the 1000A and 1000B loops are both required, in either order. |
| `oneOf` | Only one of the items can appear. |
| `seqOf` | The items appear in the order of the properties, as a sequence that repeats together. |

A group contains either loops or segments, never both, and never another group. HL7 is the exception: its groups can contain loops, segments and groups together.

A group is required, optional or repeating like any other item: list it in `required`, or make it an array. Paths in rules can leave groups out, so `Loop1000A` finds the loop inside the group.

## Segments

A segment is a line of the EDI: its ID, such as BEG, and its data elements, separated by the element separator. In OpenEDI a segment is a schema with `x-openedi-segment-id`, and its properties are its data elements, in order:

```json
"BEG": {
  "type": "object",
  "required": [ "TransactionSetPurposeCode_01", "PurchaseOrderTypeCode_02", "PurchaseOrderNumber_03", "Date_05" ],
  "properties": {
    "TransactionSetPurposeCode_01": {
      "type": "string",
      "allOf": [ { "$ref": "#/components/schemas/X12_ID_353" } ],
      "x-openedi-element-id": "353"
    },
    "PurchaseOrderTypeCode_02": {
      "type": "string",
      "allOf": [ { "$ref": "#/components/schemas/X12_ID_92" } ],
      "x-openedi-element-id": "92"
    },
    "PurchaseOrderNumber_03": {
      "type": "string", "format": "X12_AN", "minLength": 1, "maxLength": 22,
      "x-openedi-element-id": "324"
    },
    "ReleaseNumber_04": {
      "type": "string", "format": "X12_AN", "minLength": 1, "maxLength": 30,
      "x-openedi-element-id": "328"
    },
    "Date_05": {
      "type": "string", "format": "X12_DT", "minLength": 8, "maxLength": 8,
      "x-openedi-element-id": "373"
    }
  },
  "x-openedi-segment-id": "BEG"
}
```

The same three things apply as in a transaction:

- **Position.** The first property is the first data element, BEG01, the second is BEG02, and so on. The `_01` at the end of a name is only a convention; the order is what counts. A data element the guide doesn't use still needs its place, so the ones after it keep their positions: leave it in, optional.
- **Usage.** A mandatory data element goes in `required`.
- **Repeats.** A data element that repeats, which X12 separates with the repetition separator, is an array, with `maxItems`.

The schema of a segment can be used in many places. When one place needs it to be different, such as an NM1 that only allows the code 85 in NM101, make a copy of the schema with another name and change the copy. The 837P has dozens of NM1 schemas, such as `NM1_BillingProviderName` and `NM1_SubscriberName`, each with its own codes and usage.

### Telling segments apart

When several segments with the same ID can come at the same place, ediFabric looks at their codes to know which one it is reading. In the 2010 loops of an 837P, an NM1 with NM101 = 85 is the billing provider, and one with NM101 = 87 is the pay-to provider. ediFabric works this out from the code lists of the segments' first data elements. `x-openedi-segment-codes` says it explicitly:

```json
"NM1_BillingProviderName": {
  "type": "object",
  "properties": { },
  "x-openedi-segment-id": "NM1",
  "x-openedi-segment-codes": [ "X12_ID_98_40", null ]
}
```

The value is an array of up to two names of code list schemas: the code list of the first data element that identifies the segment, and of a second one when one isn't enough, or `null`. An empty array, `[]`, says the segment has no identifying codes. Without the extension, ediFabric finds the codes from where the segment is. The specs in the library have it on every segment whose codes matter, so keep it when you copy one.

## Composite data elements

A composite data element is a data element made of components, separated by the component separator, such as the C040 reference identifier: a qualifier and an ID, twice or three times. In OpenEDI a composite is a schema with `x-openedi-composite-id`, and its properties are its components, in order:

```json
"C040": {
  "type": "object",
  "required": [ "ReferenceIdentificationQualifier_01", "ReferenceIdentification_02" ],
  "properties": {
    "ReferenceIdentificationQualifier_01": {
      "type": "string",
      "allOf": [ { "$ref": "#/components/schemas/X12_ID_128" } ],
      "x-openedi-element-id": "128"
    },
    "ReferenceIdentification_02": {
      "type": "string", "format": "X12_AN", "minLength": 1, "maxLength": 30,
      "x-openedi-element-id": "127"
    }
  },
  "x-openedi-composite-id": "C040"
}
```

A segment refers to a composite with `$ref`, at its position among the segment's data elements, and an array when it repeats:

```json
"REF": {
  "type": "object",
  "required": [ "ReferenceIdentificationQualifier_01" ],
  "properties": {
    "ReferenceIdentificationQualifier_01": { },
    "ReferenceIdentification_02": { },
    "Description_03": { },
    "ReferenceIdentifier_04": { "$ref": "#/components/schemas/C040" }
  },
  "x-openedi-segment-id": "REF"
}
```

A composite contains only simple data elements. In HL7 and NCPDP a composite can also contain composites, such as the sub-components of an HL7 component. Position, usage and repeats work inside a composite as in a segment, and so do the syntax and situational notes below.

## Data elements

A simple data element is one value: a date, an amount, a name, a code. In OpenEDI it is a property of a segment or composite, of type `string`, with `x-openedi-element-id`, the data element's number in the standard's dictionary:

```json
"PurchaseOrderNumber_03": {
  "type": "string",
  "format": "X12_AN",
  "minLength": 1,
  "maxLength": 22,
  "description": "Purchase Order Number",
  "x-openedi-element-id": "324"
}
```

Every value is a string, as it is in the EDI, whatever its data type: `format` says what the string must look like, and ediFabric checks it. In the JSON of a transaction, numbers and dates stay strings, as they were in the EDI.

### Data types

The guide gives each data element a type, such as AN, N2, R, DT, TM or ID. Each has a `format`:

| Standard | format |
|---|---|
| X12 | `X12_AN` text, `X12_N0` to `X12_N7` whole numbers with 0 to 7 implied decimals, `X12_N` a number, `X12_R` a decimal number, `X12_DT` a date, `X12_TM` a time |
| EDIFACT | `EDIFACT_AN` text, `EDIFACT_A` letters, `EDIFACT_N` a number, `EDIFACT_N0` to `EDIFACT_N7` numbers with 0 to 7 decimals |
| HL7 | `HL7_AN`, `HL7_N`, `HL7_DT`, `HL7_TM`, `HL7_DTM`, and `ANY` for any data type |
| NCPDP | `NCPDP_DT`, `NCPDP_TM`, and for Telecommunication `TELCO_AN`, `TELCO_N`, `TELCO_N0` to `TELCO_N3`, `TELCO_NX`, `TELCO_D2`, `TELCO_D4`, `TELCO_DT`, `TELCO_TM` |
| VDA | `VDA_AN`, `VDA_N`, `VDA_N0` to `VDA_N7`, `VDA_DT`, `VDA_TM` |

A data element of type ID, a code, has no `format` of its own: it refers to its code list, see [Code lists](#code-lists). The values of `format` are case-sensitive.

### Lengths

`minLength` and `maxLength` are the minimum and maximum lengths of the guide, such as 1/22 for BEG03 or 8/8 for a date. Write `minLength` for every data element, including 0 when the guide allows an empty value, as the exports do. A data element with a code list takes its lengths from its codes, so it has neither.

### Usage and repeats

A mandatory data element is in the segment's `required`, as in [Segments](#segments). A data element that repeats is an array of strings:

```json
"ProductServiceIDQualifier_06": {
  "type": "array",
  "maxItems": 5,
  "items": {
    "type": "string",
    "allOf": [ { "$ref": "#/components/schemas/X12_ID_235" } ]
  },
  "x-openedi-element-id": "235"
}
```

## Code lists

Many data elements can only have certain codes, such as the purpose of a purchase order in BEG01: 00 for original, 01 for cancellation, 05 for replace. A code list is a schema of its own, of type `string`, with the codes in `enum`. The specs in the library also repeat the schema's name in `format`:

```json
"X12_ID_353": {
  "type": "string",
  "format": "X12_ID_353",
  "enum": [ "00", "01", "05" ]
}
```

A data element uses a code list by referring to it in `allOf`:

```json
"TransactionSetPurposeCode_01": {
  "type": "string",
  "allOf": [ { "$ref": "#/components/schemas/X12_ID_353" } ],
  "x-openedi-element-id": "353"
}
```

A value that isn't one of the codes is a validation error. Codes are case-sensitive and written exactly as the guide writes them.

### A code list for each place

The dictionary of a standard has one code list per data element, and a guide narrows it down where it uses the element. Element 98, the entity identifier, has hundreds of codes, but NM101 of the 837P billing provider can only be 85. Give each narrowed list its own schema and name, and refer to it where it applies:

```json
"X12_ID_98_40": {
  "type": "string",
  "format": "X12_ID_98_40",
  "enum": [ "85" ]
}
```

The specs in the library name these by the element and a number, such as `X12_ID_98_40`, but any name works.

### Code lists without codes

Some guides leave a code list to the trading partners, so it has no codes. An empty `enum` isn't allowed in OpenAPI, so mark the schema with `x-openedi-code-list` instead. Its data elements are still codes, of type ID, and any value is allowed:

```json
"X12_ID_1270": {
  "type": "string",
  "format": "X12_ID_1270",
  "x-openedi-code-list": true
}
```

Without `x-openedi-code-list`, a schema with no codes is read as text, of type AN.

## Syntax notes

Syntax notes are the rules of the standard between the data elements of one segment or composite, such as "if N103 is there, N104 must be there too". They are in `x-openedi-syntax` on the segment or composite, as an array:

```json
"N1": {
  "type": "object",
  "properties": { },
  "x-openedi-segment-id": "N1",
  "x-openedi-syntax": [ "R0203", "P0304" ]
}
```

Each note is a letter, the condition, followed by the positions of the data elements it is about, each as two digits: `03` is the third data element. `R0203` says at least one of N102 and N103 must be there, and `P0304` that N103 and N104 come together. The conditions are those of X12:

| Letter | Condition | Example | Means |
|---|---|---|---|
| `P` | Paired | `P0304` | If any of 03 and 04 is there, all of them must be. |
| `R` | Required | `R0203` | At least one of 02 and 03 must be there. |
| `E` | Exclusion | `E0405` | Not more than one of 04 and 05 can be there. |
| `C` | Conditional | `C0607` | If 06 is there, 07 must be too. With more positions, all the others must. |
| `L` | List conditional | `L030405` | If 03 is there, at least one of 04 and 05 must be too. |

A note can name more than two positions, such as `R030405`, at least one of the three. Syntax notes are checked at SNIP level 4 (Inter-segment).

## Situational notes

Implementation guides, HIPAA ones in particular, add notes of their own on top of the standard: a data element the guide doesn't use, or one that is required, or not allowed, depending on the code of another. They are in `x-openedi-situational` on the segment or composite, as an array, like syntax notes:

```json
"NM1_ReceiverName": {
  "type": "object",
  "properties": { },
  "x-openedi-segment-id": "NM1",
  "x-openedi-situational": [ "N0405", "E0402_2", "R0302_1_2" ]
}
```

There are four kinds:

| Letter | Means | Format | Example |
|---|---|---|---|
| `N` | Not used: the guide doesn't use these data elements, and they must not be there. Reported as I10, implementation "not used" data element present. | The letter and the positions | `N0405`: NM104 and NM105 are not used. |
| `I` | Not used, reported as I13, implementation dependent "not used" data element present. ediFabric Native 1 reports I10 for it. | The letter and the positions | `I06`: the sixth data element is not used. |
| `R` | Required if: the first data element is required when the second has one of the codes. | The letter, two positions, and the codes, each after an underscore | `R0302_1_2`: NM103 is required when NM102 is 1 or 2. |
| `E` | Exclusion if: the first data element must not be there when the second has one of the codes. | The letter, two positions, and the codes, each after an underscore | `E0402_2`: NM104 must not be there when NM102 is 2. |

In an `R` or `E` item, the first position is always the data element the note is about, where the error is reported, and the second is the one whose code decides. The positions are two digits each, as in syntax notes.

The not-used items, `N` and `I`, are requirements of the implementation guide, so they are checked from SNIP level 2. `R` and `E` depend on other values, so like syntax notes they are checked at SNIP level 4 (Inter-segment). ediFabric Native 1 checks them all at SNIP level 4.

When a note depends on something other than a data element of the same segment, such as a segment in another loop, write it as a rule instead.

## Rules

The structure says what a transaction can contain. Rules check what the structure can't: that amounts balance, that a segment or data element is there, or isn't, depending on values elsewhere in the transaction, and that a data element has one of a set of codes or values in one particular place. They are in `x-openedi-rules` on the transaction, as an array:

```json
"TS837P": {
  "x-openedi-message-id": "837",
  "x-openedi-message-standard": "X12",
  "x-openedi-message-version": "005010X222A1",
  "x-openedi-rules": [
    {
      "id": "837P-CLM02",
      "description": "The total claim charge amount (CLM02) must equal the sum of the line item charge amounts (SV102) of the claim.",
      "scope": "Loop2300",
      "assert": "@CLM.#02 = sum(Loop2400.@SV1.#02)",
      "snip": 3
    },
    {
      "id": "CLM03-POS11",
      "scope": "Loop2300",
      "when": "@CLM.#05.#01 = '11'",
      "target": "@CLM.#03",
      "usage": "required"
    }
  ]
}
```

The first rule is a balancing rule: in each 2300 claim loop, CLM02 must equal the total of SV102 in the claim's 2400 service lines. The second is a situational rule: in each claim whose place of service, CLM05-01, is 11, CLM03 is required.

ediFabric Native and the ediFabric Cloud API check the rules, which they get from the Native model built from the OpenEDI file. Rules are for X12 only, and the C# templates of ediFabric .NET don't carry them. Rules need ediFabric Native 2.0.0 or later: Native 1 gets the model it was released with, and validates without them.

### Rule properties

- **id**
  The rule's ID. Its errors are reported with it.
- **description**
  What the rule checks, in words. Optional.
- **scope**
  The loop or segment the rule is checked in, once for every occurrence of it. It matches every loop or segment whose path ends with it, so `Loop2300` is the 2300 loop wherever it is, and `Loop2310A.@REF` is each REF of the 2310A loop. Without a scope, the rule is checked once for the whole transaction.
- **when**
  The condition the rule applies on, such as `@CLM.#05.#01 = '11'`. Without one, the rule always applies.
- **assert**
  What must be true, such as `@CLM.#02 = sum(Loop2400.@SV1.#02)`. When it's false, that's a balancing error, checked at SNIP level 3 (Balancing), unless **error** chooses another.
- **target**
  The segment or data element the rule is about, where its error is reported. A rule with an assert and no target reports on the first path in the assert. It's in the scope, and can't go up with `^`.
- **usage**
  `required`: the target must be there. `notused`: the target must not be there.
- **codes**
  The codes the target data element can have.
- **values** and **patterns**
  The values the target data element can have, and regular expressions; a value that isn't in the list must match one of them as a whole.
- **error**
  The error a failure is reported with: `balancing`, `code` (code value not used in implementation) or `pattern` (implementation pattern match failure). Without it, an assert reports `balancing`, codes report `code`, and values and patterns report `pattern`. An assert that reports `code` or `pattern` is checked at SNIP level 4 (Inter-segment). Optional, and not for usage, which reports its own errors.
- **snip**
  The SNIP level the rule is checked at, 1 to 4, so validation at a lower level leaves it out: such as 2 for a requirement of one element, like its format, 3 for balancing and 4 for a situational rule. Without it, an assert that reports `balancing` is checked at SNIP level 3 (Balancing), and every other rule at SNIP level 4 (Inter-segment). Optional.
- **enabled**
  `false` keeps a rule in the file without checking it. It's `true` when left out.

Each rule has one of: **assert**, **usage**, **codes**, or **values** and **patterns**. Usage, codes, values and patterns need a target, and are checked at SNIP level 4 (Inter-segment) unless **snip** says another.

### Paths

A path goes down from the scope, one step per level, with dots between the steps. A step can be:

- A property name of the OpenEDI schemas, such as `Loop2400.SV1_ProfessionalService.LineItemChargeAmount_02`.
- `@ID`, the ID of a loop, segment, composite or data element, such as `@SV1`. `@CLM#02` is short for `@CLM.#02`.
- `#NN`, the position of a data element in its segment, or of a component in its composite, from 01, such as `@CLM.#05.#01`.
- `*`, any one item, or `**`, any number of levels, such as `**.@CAS.#03`.

Groups marked with **x-openedi-group-type** can be left out of a path. A path to a data element that repeats, or that's in a loop that repeats, has all of its values.

A path that starts with `^` goes up from the scope, for a rule that depends on a value outside its loop. `^Loop2000B.@SBR.#09` is the SBR09 of the 2000B loop the scope's occurrence is in, so a rule with the scope `Loop2400` and the condition `^Loop2000B.@SBR.#09 = 'CI'` is checked on each service line of a subscriber whose SBR09 is CI. When the step after `^` isn't a loop around the scope, the path is in the nearest loop around it that has it, or in the transaction, so `^@BHT.#06` is the BHT06 of the transaction. The paths of the scope and `^` paths can be in the same condition, such as `^Loop2300.@CLM.#05.#01 = '11' and @SV1.#07.#01 = '2'`. A value that comes after the scope's loop counts too, as each occurrence is checked when the loop around it ends. A rule with a `^` path needs a scope, its target can't be a `^` path, and an assert that starts with one needs a target.

In a segment scope, paths start at the segment, so `#02` is a data element of the segment's occurrence. A rule with the scope `@REF`, the condition `#01 = 'EI'`, the target `#02` and a pattern is checked on each REF whose REF01 is EI, while in a loop scope `@REF.#01` is the REF01 of the loop's first REF. A `^` path goes up to the loops around the segment, so `^@NM1.#08` is the NM108 of the REF's loop.

### Expressions

Conditions and asserts work with paths, numbers such as `10`, and strings in single quotes such as `'11'`. Write a quote inside a string as two quotes.

- Arithmetic: `+`, `-`, `*` and `/`. Amounts are decimals, and N0 to N9 data elements get their implied decimals.
- Comparison: `=`, `!=` or `<>`, `<`, `<=`, `>`, `>=`, `in` and `not in`.
- Lists: `in (...)` and `not in (...)` take numbers, strings and paths, and a path in the list stands for all its values, so `@SVD.#01 in (^Loop2300.Loop2320.Loop2330B.@NM1.#09)` is true when SVD01 is the identifier of any other payer of the claim.
- Logic: `and`, `or`, `not` and parentheses.
- Functions: `sum(path, ...)`, the total of all the values; `count(path)`, how many values there are; `exists(path)`, whether there's any; `unique(path, ...)`, whether no value repeats; `npi(path, ...)`, whether every value is a National Provider Identifier, ten digits with its check digit; and `sumif(keys, key, values)`, the total of the values whose key, in the same segment, is the key, such as `sumif(**.@SVD.#01, Loop2330B.@NM1.#09, **.@SVD.#02)`. When `unique` or `npi` fails, the error is reported at the value that repeats or isn't valid.

### Built-in rules

A HIPAA transaction whose message object has no **x-openedi-rules** gets the balancing rules ediFabric checks out of the box: the claim totals of the 837P, 837I and 837D, the claim, service line and payment totals of the 835, and the remittance and payment totals of the 820. The OpenEDI files of the HIPAA models list them, so you can change them, turn them off with `"enabled": false`, or add your own next to them. An empty array, `"x-openedi-rules": []`, turns them all off.

SEF files bring their rules with them: see [Migrate SEF to OpenEDI](https://www.edifabric.com/docs/getting-started/migrate-sef-to-openedi.html#the-semrefs-section-for-semantic-rules).

## Custom JSON properties

The JSON that ediFabric Native and Cloud write for a transaction has one property for each loop, segment and data element. Sometimes your application wants more: the sender of the interchange next to each claim, the number of line items, or a total worked out from the amounts. A custom property adds one, to a transaction, a loop or a segment. It is a property marked with `x-openedi-custom`, which says where its value comes from:

```json
"Loop_2300_837P": {
  "type": "object",
  "properties": {
    "CLM_ClaimInformation": { "$ref": "#/components/schemas/CLM_ClaimInformation" },
    "Sender": {
      "type": "string",
      "x-openedi-custom": { "source": "context", "ref": "interchange.senderId" }
    },
    "ServiceLines": {
      "type": "integer",
      "x-openedi-custom": { "source": "count", "ref": "LX" }
    },
    "ChargeDifference": {
      "type": "number",
      "x-openedi-custom": { "source": "expr", "ref": "CLM02 - sum(SV102)" }
    }
  },
  "x-openedi-loop-id": "2300"
}
```

When ediFabric writes the JSON of each 2300 loop, it adds `Sender`, `ServiceLines` and `ChargeDifference` to it, worked out from the loop's segments. Custom properties have no position: they don't change the EDI, and building EDI from the JSON leaves them out.

| source | ref | The value |
|---|---|---|
| `const` |  | `value`, the same every time, such as `{ "source": "const", "value": "ACME" }`. |
| `element` | A data element, such as `BEG03`, or a component, such as `CLM05-01` | The first value of that data element in the object. |
| `sum` | A data element, such as `SV102` | The total of all its values in the object. Left out when there are none. |
| `count` | A segment ID, such as `LX` | How many of those segments the object has. |
| `context` | A value of the envelope, such as `interchange.senderId` | That value of the interchange, group or transaction the object is in. |
| `expr` | An expression, such as `CLM02 - sum(SV102)` | Numbers, data elements, `sum(...)`, `count(...)`, `+`, `-`, `*`, `/` and parentheses. Left out when a data element it uses isn't there. |

The values of `context` are `interchange.senderQualifier`, `interchange.senderId`, `interchange.receiverQualifier`, `interchange.receiverId`, `interchange.date`, `interchange.time`, `interchange.version`, `interchange.controlNumber`, `interchange.usage`, `group.functionalId`, `group.senderId`, `group.receiverId`, `group.date`, `group.time`, `group.controlNumber`, `group.agency`, `group.version`, `transaction.id`, `transaction.controlNumber`, `transaction.implementation` and `transaction.model`.

The `type` of a custom property is `string`, `integer`, `number` or `boolean`, and the value is written as that type. `"x-openedi-custom": true` declares a property your application fills in itself: ediFabric allows it in the JSON and leaves it out of the EDI.

A custom property's name can't look like a loop, a segment or a data element, so building EDI from the JSON can tell them apart: not `Model`, not ending in an underscore and a number such as `_02`, and not starting like `Loop2300`, `AllNM1` or a segment ID such as `CLM`. Custom properties need ediFabric Native 2.0.0 or later, and the C# templates of ediFabric .NET don't carry them.

## OpenEDI and C# templates

ediFabric .NET reads its models from C# templates, which are generated from OpenEDI. A C# template has everything about the structure of a transaction, its codes and its syntax notes, but not all of OpenEDI. These stay in the OpenEDI file and are left out of the C#:

- The rules, `x-openedi-rules`.
- Custom JSON properties, `x-openedi-custom`.
- A second `R` or `E` situational note on the same data element: the C# keeps the first.

The EDI Spec Builder lists what a spec's C# leaves out under its C# tab. ediFabric Native and Cloud use all of it.

## Where to get OpenEDI files

You rarely need to write an OpenEDI file from nothing. Start from one of these:

- The [EDI Spec Library](https://www.edifabric.com/specs/index.html) has the standard transactions of these standards as OpenEDI, to view, download and copy:
  - [ASC X12](https://www.edifabric.com/docs/standards/x12-2040-to-x12-4010.html)
  - [HIPAA X12](https://www.edifabric.com/docs/standards/x12-hipaa-4010-and-x12-hipaa-5010.html)
  - [UN EDIFACT](https://www.edifabric.com/docs/standards/edifact-1911-to-edifact-d97a.html)
  - [GS1 EANCOM](https://www.edifabric.com/docs/standards/eancom-d93a-d96a-and-d01b.html)
  - [HL7](https://www.edifabric.com/docs/standards/hl7-2-6.html)
  - [NCPDP TELCO](https://www.edifabric.com/docs/standards/ncpdp-telecommunications-d0.html)
  - [NCPDP SCRIPT](https://www.edifabric.com/docs/standards/ncpdp-script-10-6.html)
  - [IATA EDIFACT](https://www.edifabric.com/docs/standards/iata-padis.html)
  - [VDA](https://www.edifabric.com/docs/standards/vda-4905-4906-4908-4913-4915.html)
- The [EDI Spec Builder](https://www.edifabric.com/spec-builder/index.html) copies a standard spec for you to change for a trading partner, and checks your changes as you make them.
- An SEF file converts to OpenEDI, rules and all: see [Migrate SEF to OpenEDI](https://www.edifabric.com/docs/getting-started/migrate-sef-to-openedi.html).

## Changes from version 2.0.0

- **What each item can contain.** The items each kind can contain are defined: a group contains either loops or segments, not both, and a composite contains only simple data elements, with the HL7 and NCPDP exceptions. See [What each item can contain](#what-each-item-can-contain).
- **Rules.** `x-openedi-rules` on the transaction: balancing, situational, code and value rules with paths and expressions, and the built-in HIPAA balancing rules. See [Rules](#rules).
- **Custom JSON properties.** `x-openedi-custom` adds computed or application properties to the JSON of a transaction. See [Custom JSON properties](#custom-json-properties).
- **Telling segments apart.** `x-openedi-segment-codes` names the code lists that identify a segment, instead of leaving them to be worked out from where it is. See [Telling segments apart](#telling-segments-apart).
- **Code lists without codes.** `x-openedi-code-list` marks a code list left to the trading partners. See [Code lists without codes](#code-lists-without-codes).
- **Numbered loops.** `x-openedi-loop-seq` is the position of the segment in the loop whose first data element holds the number, and `x-openedi-loop-seq-offset` sets where the numbers start. See [Numbered loops](#numbered-loops).
- **Situational notes.** `I`, a not-used data element reported as I13, joins `N`, `R` and `E`, and the SNIP level each kind is checked at is defined. See [Situational notes](#situational-notes).
- **Lengths.** `minLength` is written for every data element, including 0 when the guide allows an empty value. See [Lengths](#lengths).
- **Standards and data types.** `x-openedi-message-standard` also takes `HL7`, `SCRIPT`, `TELCO` and `VDA`, with their `format` values. See [The transaction](#the-transaction) and [Data types](#data-types).
- **The guide.** The document is rewritten as a guide that builds a file from the ground up, with an example you can copy for each item, and the images are replaced with JSON.
