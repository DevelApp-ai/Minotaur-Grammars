# Dataverse (Dataverse)

Minotaur grammar for Microsoft Dataverse metadata surfaces: OData CSDL/EDMX
`$metadata` documents and unpacked Power Platform solution XML. Lexing
surface engine-verified (Conformance.txt + Examples.txt pin,
GreedyLongestMatch).

## Syntax sketch

```xml
<!-- CSDL/EDMX $metadata -->
<Schema Namespace="Microsoft.Dynamics.CRM">
  <EntityType Name="account">
    <Key><PropertyRef Name="accountid"/></Key>
    <Property Name="name" Type="Edm.String" MaxLength="160"/>
    <NavigationProperty Name="primarycontactid" Type="mscrm.contact"/>
  </EntityType>
  <Action Name="WinOpportunity" IsBound="true">
    <Parameter Name="Status" Type="Edm.Int32"/>
  </Action>
  <EnumType Name="accountcategorycode">
    <Member Name="PreferredCustomer" Value="1"/>
  </EnumType>
</Schema>

<!-- Unpacked solution XML -->
<entities><entity>
  <name>account</name>
  <attributes><attribute><logicalname>name</logicalname></attribute></attributes>
  <relationships><relationship><schemaname>contact_customer_accounts</schemaname></relationship></relationships>
</entity></entities>
```

## Coverage

- **CSDL/EDMX $metadata**: `Schema`, `EntityType`, `ComplexType`, `Property`,
  `NavigationProperty`, `Key`/`PropertyRef`, `Association`/`AssociationSet`,
  `ReferentialConstraint`/`Principal`/`Dependent`/`OnDelete`, `EnumType`/
  `Member` (OptionSet), `Action`, `Function`, `Parameter`, `ReturnType`,
  `EntityContainer`, `EntitySet`, `Annotation`/`Annotations`,
  `Documentation`/`Summary`/`LongDescription`
- **Unpacked solution XML**: `entities`/`entity`, `attributes`/`attribute`,
  `relationships`/`relationship`, `forms`/`form` (+ `formxml`), `views`/`view`
  (+ `fetchxml`, `layoutxml`), `workflows`/`workflow` (+ `xrm`),
  `connectionreferences`/`connectionreference`,
  `environmentvariables`/`environmentvariable`, `customization`,
  `localizednames`/`localizedname`, `descriptions`/`description`,
  `logicalname`, `physicalname`, `schemaname`, `displayname`, `attributetype`,
  `entitysetname`, and related property elements
- XML 1.0 well-formed subset: prolog, elements, attributes, character data,
  entity/char references, CDATA sections, comments, processing instructions

## Deliberate exclusions and limits

- This grammar covers the XML document structure and Dataverse-specific
  element names as lexer tokens; semantic validation (type checking,
  referential integrity) is a consumer concern, not a grammar concern
- Data-config grammars stay out of the legacy `grammar-index.json`
  (YAML #181 precedent); resolve by folder path `data-config/dataverse/`
- Content rules never cross `<` (Minotaur#278 xml lesson); whole CDATA,
  comment, and PI tokens lex as single prioritized tokens

Implements issue #319.
