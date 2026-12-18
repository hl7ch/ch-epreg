All significant changes to this FHIR implementation guide will be documented on this page.

### STU 1 Sequence - v1.0.3 (unreleased)

### STU 1 Sequence - v1.0.2 (2026-12-18)
Technical correction: only one CH Core version in the dependencies.
* Update dependencies
   * CH LAB-Report: 2.0.0 -> 2.0.1 (CH LAB-Report 2.0.0 still depends on CH Core 6.0.0, 2.0.1 on CH Core 7.0.0)

### STU 1 Sequence - v1.0.1 (2026-12-18)
Updated dependencies; applied corresponding IG updates and technical fixes required by the updated HL7 IG Publisher.
* Update dependencies
   * CH Core: 6.0.0 -> 7.0.0
   * hl7.terminology.r4: 7.0.1 -> 7.5.0
* Fixes for QA errors: unique titles for the examination examples (mother/child), link to the package download

### STU 1 (2025-12-16)

#### Open Issues
* [#10](https://github.com/hl7ch/ch-epreg/issues/10): Missing SCT concepts for 'social father' and 'social mother'

See also open issues on [GitHub](https://github.com/hl7ch/ch-epreg/issues).

#### Added 
* [#25](https://github.com/hl7ch/ch-epreg/issues/25): Add guidance for narrative representation
* [#32](https://github.com/hl7ch/ch-epreg/issues/32)/[#31](https://github.com/hl7ch/ch-epreg/issues/31)/[#33](https://github.com/hl7ch/ch-epreg/issues/33) (-> [CH Core #394](https://github.com/hl7ch/ch-core/issues/394)): Remark on the use of Swiss core artifacts and their impact on the relationship between the different exchange formats
* [#20](https://github.com/hl7ch/ch-epreg/issues/20): Note on document consolidation
* [#29](https://github.com/hl7ch/ch-epreg/issues/29): Add use case with a twin pregnancy

#### Changed / Updated 
* [#15](https://github.com/hl7ch/ch-epreg/issues/15)/[#22](https://github.com/hl7ch/ch-epreg/issues/22)/[#30](https://github.com/hl7ch/ch-epreg/issues/30): Rename number extension to examination sequence extension and update description to clarify the (re-) usage
* [#12](https://github.com/hl7ch/ch-epreg/issues/12): Blood Type: stay with the current modelling approach and the VS. Update link in mapping notes to the reintroduced UV IPS VS
* [#21](https://github.com/hl7ch/ch-epreg/issues/21): Change cardinality in the concept paper and mapping for 'Untersuchung' and 'Ultraschall' from 0..1 to 0..*, add note to section.text in Composition, that a narrative has to contain information about the whole section content
* [#23](https://github.com/hl7ch/ch-epreg/issues/23): Remove note extension as the concept element 'Bemerkungen' is not yet represented in the use cases
* [#24](https://github.com/hl7ch/ch-epreg/issues/24): Use Appointment instead of Planned Next Pregnancy Visit extension
* [#46](https://github.com/hl7ch/ch-epreg/issues/46): Update UV IPS link from ci build to stable version (published in the meantime)
* [#26](https://github.com/hl7ch/ch-epreg/issues/26): Usage of UV Extension: Contact Priority instead of CH EPREG Extension: Primary Contact to define the primary contact in case of an emergency

#### Fixed 
* [#14](https://github.com/hl7ch/ch-epreg/issues/14), [#28](https://github.com/hl7ch/ch-epreg/issues/28): Typos
* [#27](https://github.com/hl7ch/ch-epreg/issues/27): Clarify meaning 'Namenszusatz' and fix mapping

#### Resolved issues with no impact on the actual IG or its content
* [#34](https://github.com/hl7ch/ch-epreg/issues/34): Deprecated extensions

### STU 1 Ballot (2025-05-22)
Initial published version.

#### Open Issues
* [#10](https://github.com/hl7ch/ch-epreg/issues/10): Missing SCT concepts for 'social father' and 'social mother'

See also open issues on [GitHub](https://github.com/hl7ch/ch-epreg/issues).
