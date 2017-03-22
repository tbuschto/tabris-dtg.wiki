The following features are considered, roughly in order of priority:

Short-Term:
* Allow importing custom widgets directly (xml.ts file) or via re-export of an extending class (.ts)
* Detect Custom Widget base type on import: Treat imported widgets as their base type.
* Allow importing multiple widgets within the same XML namespace.
* Batch convert: Convert all xml files within a given directory tree.
* Write a README
* Upload to npm

Long-Term:
* Resource Collections: Provide a way to define a resource once and use it by reference in any xml file.
* Custom Properties: Allow Custom widgets to define new properties within xml so they can be accessed on import.
* Resource merging: Allow multiple resource collections to be merged implicitly or explicitly
* One-Way data binding: Allow properties to be updated based on change events of other objects.
* Conditional Resources: Allow resources to be defined based on platform, screensize, language, etc...
* Conditional UI parts: Allow parts of a UI tree to be selected based on platform, etc...
* Dynamic UI: Allow parts of a UI to be hidden/made visible/be replaced due to changing parameters, e.g. orientation 
* Watch Mode: Watch xml files and convert them on change. Avoid having dtg and typescript both watching in separate threads.
* Tooling: Validation
* tooling: Autocomplete
* Tooling: Template
