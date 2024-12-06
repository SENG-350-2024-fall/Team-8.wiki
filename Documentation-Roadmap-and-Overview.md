---
NOTE: This template is from [Software Architecture Documentation Template](https://wiki.sei.cmu.edu/confluence/display/SAD/Documentation+Roadmap+and+Overview) and is used in [The Java Pet Store](https://wiki.sei.cmu.edu/confluence/display/SAD/PetStore+DocumentRoadmap). Alternatively, we could follow what [Adventure Builder](https://wiki.sei.cmu.edu/confluence/display/SAD/AdventureBuilder+Documentation+Roadmap) does and use the following sections instead:
- Scope and summary
- How the documentation is organized
- View overview
- How stakeholders can use the documentation

---

# Documentation Roadmap and Overview
Sub-parts of this section provide information that will help readers or users of the Software Architecture Document (SAD) quickly find information that will enable them to do their jobs. Readers of the SAD seeking an overview should begin here, as should readers interested in finding particular information to answer a specific question.
- How the SAD is organized explains the information that is found in each section of the SAD.
- How a view is documented explains how architectural views are documented in this SAD.

## Purpose and Scope of the SAD
This document describes the architecture of the Mr.Ed application developed by Team 8 for the SENG 350 project at UVIC. Mr.Ed is a javascript application containing 71 source files set up using React. A thorough description of Mr.Ed can be found [here](https://github.com/SENG-350-2024-fall/Team-8/wiki)

This documents structure follows the [Software Architecture Documentation Template] (https://wiki.sei.cmu.edu/confluence/display/SAD/Documentation+Roadmap+and+Overview) and the [Java Pet store document example](https://wiki.sei.cmu.edu/confluence/display/SAD/PetStore+DocumentRoadmapoutlined) provided by the instructor.

The architecture outlined in this document is based on our implementation of Mr.Ed and the instructions provided in the grading scheme an requirements for milestones for the SENG 350 project.
The system architecture comprises of the structure of the software, the softwares elements and the relationship between these components.


## How the SAD Is Organized
This section provides a narrative description of the seven major sections of the SAD and the overall contents of each. Readers seeking specific information can use this section to help them locate it more quickly.

This SAD is organized into the following seven sections:
- This Documentation Roadmap and Overview provides information about this document and its intended audience. It provides the roadmap and document overview. Every reader who wishes to find information relevant to the software architecture described in this document should begin by reading this section, which describes how the document is organized, and where information may be found.
- [Architecture Background](./Architecture-Background) provides information about the software architecture. It describes the background and rationale for the software architecture. It explains the constraints and influences that led to the current architecture, and it describes the major architectural approaches that have been utilized in the architecture.
- [Views](./Views) and [Mapping Between Views](./Mapping-Between-Views) specify the software architecture.
- [Referenced Materials](./Referenced-Materials) and [Glossary and Acronyms](./Glossary-and-Acronyms) provide reference information. [Referenced Materials](./Referenced-Materials) provides look-up information for documents that are cited elsewhere in this SAD. [Glossary and Acronyms](./Glossary-and-Acronyms) is an index of architectural elements and relations giving their definition, and where each is used in this SAD.

## How a View Is Documented (not used in [The Java Pet Store](https://wiki.sei.cmu.edu/confluence/display/SAD/PetStore+DocumentRoadmap))
1. Primary Presentation
- Is usually graphical
- Should include a key that explains the notation
- Shows elements and relations among them
- Shows the information you want to convey about the view first
- Should identify elements that are external to scope of the view
  - If external entities are not clearly marked in the diagram, consider adding a context diagram
2. Element Catalog
- Explains elements depicted in primary presentation and their properties
- Is usually a table with element name and textual description
- May contain interface documentation
- May contain behavior documentation
3. Variability Guide
- Points where system can be parameterized or reconfigured. Examples:
  - Number of instances in a pool
  - Support for plug-ins or add-ons
  - Support for different versions of OS, database server or runtime environment
- Maybe the view is a reference architecture
  - Provide guidelines to instantiate it
4. Other Information
- Description and rationale for important design decisions (including relevant rejected alternatives)
- Results of analysis, prototypes and experiments
  - Context diagram
5. Parent View
- If the current view is the refinement of another view, indicate which one