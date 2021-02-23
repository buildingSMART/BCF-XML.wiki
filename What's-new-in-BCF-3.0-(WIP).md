```
A list of changes to be discussed and finalised in the November 2020 virtual hackathon. 
```
# General

1. Improved BCF Test Cases [#185](https://github.com/buildingSMART/BCF-XML/pull/185)
2. Clarify path separator is forward slash `/` [#180](https://github.com/buildingSMART/BCF-XML/issues/180)
3. Mandate lowercase GUIDs in XML and filenames [#190](https://github.com/buildingSMART/BCF-XML/issues/190)
4. Clarify Bitmap height [#194](https://github.com/buildingSMART/BCF-XML/issues/194)
5. UTC as Default Timezone [#197](https://github.com/buildingSMART/BCF-XML/issues/197)
6. Fix bugs in XML Schema Definitions [#183](https://github.com/buildingSMART/BCF-XML/issues/183), [#187](https://github.com/buildingSMART/BCF-XML/issues/187), [#188](https://github.com/buildingSMART/BCF-XML/issues/188), [#189](https://github.com/buildingSMART/BCF-XML/issues/189), [#195](https://github.com/buildingSMART/BCF-XML/issues/195), [#198](https://github.com/buildingSMART/BCF-XML/issues/198)
7. Remove the `DetailedVersion` element in `bcf.version`
8. Change extensions to use an XML instance instead of being an XSD that redines `markup.xsd` for easier handling in client applications
9. Move commonly used types in XSD schemas to shared files for reusability
10. Refactor and cleanup existing schemas to provide a better and more consistent developer experience

# Topics

1. `server_id` on export
2. Deprecate `index`
3. Clarify that `TopicType` and `TopicStatus` are required [#303](https://github.com/buildingSMART/BCF-XML/pull/303)

# Viewpoints

1. Enhance and clarify the [camera definition](https://github.com/buildingSMART/BCF-XML/tree/release_2_2/Documentation#camera)
2. Clarify handling of decomposed objects [#167](https://github.com/buildingSMART/BCF-XML/issues/167)
3. Align `ViewSetuphHints` with BCF-API #174](https://github.com/buildingSMART/BCF-XML/issues/174)
4. Remove default snapshot and viewpoint filename convention [#179](https://github.com/buildingSMART/BCF-XML/issues/179)
5. Clarify ClippingPlane Direction [#193](https://github.com/buildingSMART/BCF-XML/issues/193)

# Comments

1. Comment text should not be empty [#196](https://github.com/buildingSMART/BCF-XML/issues/196)

# Document References

1. Mandatory reference GUID [#158](https://github.com/buildingSMART/BCF-XML/issues/158)

# Documents

1. Added `documents.xml` to better manage document exchange 
2. Clarified that document files should be stored under a `/Documents`  folder at the root of the BCF file

# Under Discussion or deferred to BCF 3.x
1. Additional Properties [#161](https://github.com/buildingSMART/BCF-XML/issues/161)
2. Topic markers (pins) [#86](https://github.com/buildingSMART/BCF-XML/issues/86)
3. Component data for non-geometric authoring tools [#99](https://github.com/buildingSMART/BCF-XML/issues/99)
4. Normalize Camera Direction [#178](https://github.com/buildingSMART/BCF-XML/issues/178)
