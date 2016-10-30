CAMSA works with assemblies, that are represented as sets of individual assembly points (links between (oriented) scaffolds). Such format allows for a very broad range of scaffold assemblies obtained from multiple techniques to be processed using the single framework.

CAMSA looks at order and orientation of scaffolds along chromosomes, thus it is expected that all of the input scaffold assemblies are built on the same set of input scaffolds (some scaffolds might be missing from some of the assemblies). It is expected that each genomic region is represented uniquely with a scaffold or a gap, and all of the scaffolders were working in terms of ordering and orienting scaffolds.

Format specs
--
As was mentioned previously, CAMSA expects each assembly to be represented as a set of individual assembly points between pairs of scaffolds, on which all of the input scaffold assemblies are comprised of.

The standard CAMSA input file is a tab separated text-based file with a header and then a list of assembly points (one per line). An example is shown below:

