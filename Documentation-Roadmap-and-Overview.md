---

# Documentation Roadmap and Overview
Sub-parts of this section provide information that will help readers or users of the Software Architecture Document (SAD) quickly find information that will enable them to do their jobs. Readers of the SAD seeking an overview should begin here, as should readers interested in finding particular information to answer a specific question.
- How the SAD is organized explains the information that is found in each section of the SAD.
- How a view is documented explains how architectural views are documented in this SAD.

## Purpose and Scope of the SAD
This document describes the architecture of the Mr.Ed application developed by Team 8 for the SENG 350 project at UVIC. Mr.Ed is a javascript application containing 71 source files set up using React. A thorough description of Mr.Ed can be found [here](https://github.com/SENG-350-2024-fall/Team-8/wiki)

This documents structure follows the [Software Architecture Documentation Template](https://wiki.sei.cmu.edu/confluence/display/SAD/Documentation+Roadmap+and+Overview) and the [Java Pet store document example](https://wiki.sei.cmu.edu/confluence/display/SAD/PetStore+DocumentRoadmapoutlined) provided by the instructor.

The architecture outlined in this document is based on our implementation of Mr.Ed and the instructions provided in the grading scheme an requirements for milestones for the SENG 350 project.
The system architecture comprises of the structure of the software, the softwares elements and the relationship between these components.


## How the SAD Is Organized


- The Documentation Roadmap contains an overview of the entire document and a roadmap to other sections of the document.
- [Architecture Background](./Architecture-Background) Describes the software architecture. Explains the the background and rationale of the architecture as well as the major architectural approaches of the software. provides information about the software architecture. It describes the background and rationale for the software architecture. It explains the constraints and influences that led to the current architecture, and it describes the major architectural approaches that have been utilized in the architecture.
- [Views](./Views) The views depict different systems structures.
- [Mapping Between Views](./Mapping-Between-Views) demonstrates how different views map to each other.
- [Referenced Materials](./Referenced-Materials) List of outside documents referenced by the SAD
- [Glossary and Acronyms](./Glossary-and-Acronyms) index of definitions of technical terms and architectural elements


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