CAMSA is primarily written in Python programming language and is distributed via PyPI. This allows for the seamless installation process and further usage. During the [installation](https://github.com/compbiol/CAMSA/wiki/Installation) process all runnable scripts are automatically added to the path of the user (system), where CAMSA in installed. 

Preparing input
--
CAMSA input format is described on the [input wiki page](https://github.com/compbiol/CAMSA/wiki/Input). This format is not common for conventional scaffolders, and thus some data preparation can be in order for CAMSA to be able to process it. We include multiple built-in conversion scripts, that can automate the translation of the more common scaffold assemblies formats (FASTA, AGPv2.0, GRIMM etc) into the CAMSA one.

The overall usage description for these conversion utils is as follows:

    xxx2camsa_points.py args

where ``xxx`` stands for the format, that input scaffold assembly is in. For each specific conversion util script on all supported format script please refer to the [utils wiki page](https://github.com/compbiol/CAMSA/wiki/Utils).

Quick links: 

* [FASTA utils](https://github.com/compbiol/CAMSA/wiki/Utils-FASTA)
* [AGPv2.0 utils](https://github.com/compbiol/CAMSA/wiki/Utils-AGP)
* [GRIMM utils](https://github.com/compbiol/CAMSA/wiki/Utils-GRIMM)

Running CAMSA
--
Once you have the input prepared in the CAMSA assembly points format, the actual execution of CAMSA (with no additional options) is very simple and straightforward:

    run_camsa.py f1.camsa.points [f2.camsa.points ...] -o output_dir

We emphasize, that input assemblies can be all represented in a single file, or be spread across multiple files. The columns ``origin`` is responsible for the name of the assembly, that each assembly points comes from. We find it convenient, to separate different input scaffold assemblies into different files, but CAMSA is flexible in terms of how input fi spread out.

Here is the output of CAMSA being ran with ``-h``/``--help`` flags:
```
usage: run_camsa.py [-h] [-c CONFIG] [--c-cw-exact C_CW_EXACT]
                    [--c-cw-candidate C_CW_CANDIDATE]
                    [--c-merging-cw-min C_MERGING_CW_MIN]
                    [--c-merging-strategy {progressive-merging,maximal-matching}]
                    [--c-merging-cycles] [--version] [-o O_DIR]
                    [--o-merged-format O_MERGED_FORMAT]
                    [--o-subgroups-format O_SUBGROUPS_FORMAT]
                    [--o-conflicts-format O_CONFLICTS_FORMAT]
                    [--o-initial-format O_INITIAL_FORMAT]
                    [--c-logging-level {0,10,20,30,40,50}]
                    [--c-logging-formatter-entry C_LOGGING_FORMATTER_ENTRY]
                    points [points ...]
```

``run_camsa.py``, as all other runnable scripts in CAMSA distribution can be configured both through the command line arguments, as well as through the config files (for all option, that start with ``--`` in the arguments list).

Preparing output
--