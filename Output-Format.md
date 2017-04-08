The format of the Zotero output is constrained by what Voyant is able to import. Performing the full-text extraction ourselves (as in Paper Machines) would complicate matters considerably, so it should be avoided if possible.

Currently (2017-04-08), it appears the only Voyant archive format that supports having metadata separate from the actual documents is the [BagIt extractor](https://github.com/sgsinclair/trombone/blob/00532be94012fd074d82caa0c569e7f8a3f15e4d/src/main/java/org/voyanttools/trombone/input/extract/BagItExtractor.java). This extractor is presently intended to process output from the [Canadian Writing Research Collaboratory](http://www.cwrc.ca/en/), which seems to be using the [Islandora BagIt](https://github.com/Islandora/islandora_bagit) module.

The example file ["BagIt-Multiple-Documents.zip"](https://github.com/sgsinclair/trombone/raw/00532be94012fd074d82caa0c569e7f8a3f15e4d/src/test/resources/org/voyanttools/trombone/texts/formats/BagIt-Multiple-Documents.zip) serves as a model of this format.

The BagItExtractor expects three files: MODS.bin, DC.xml, and CWRC.bin; if any is missing, it will cancel the extraction.