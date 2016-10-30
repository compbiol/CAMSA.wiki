CAMSA employs its own format for working with scaffold assemblies, and thus we provide a set of utility scripts to help researchers convert scaffold assemblies from various formats to CAMSA and back. Some utils depend on additional python packages (e.g, ``fasta2camsa_points.py`` utilizes BioPython and MUMmer), and their installation shall be performed.

FASTA
--
This section describes a set of utility scripts, that are designed to work with both CAMSA and FASTA formats, and translate one into another and vice versa. FASTA utility scripts depend on an additional Python package, that raw CAMSA does not require [BioPython](https://github.com/biopython/biopython.github.io/). To make sure the dependency is satisfied, make sure to run

    pip install camsa[fasta]

>Note, that installation of BioPython package prompted by this command shall be performed in the same environment, in which CAMSA was installed.

AGPv2.0
--

GRIMM
--
While usually used for working with gene orders in the area of phylogenetics and ancestral genome reconstruction, GRIMM format can be used to describe a scaffold assembly as an oriented order of scaffolds along chromosomes. We note that GRIMM does not support semi/un-oriented assembly points, nor does it provide information about gaps.

To get the pre-release version of ``grimm2camsa_points.py`` script please contact our lab (aganezov[at]gwu.edu) directly, as this script is not currently included in the CAMSA distribution, but will be shortly.