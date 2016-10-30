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

Below is the output of CAMSA being run with ``-h``/``--help`` flags, that explains all possible command line arguments, as well as their description:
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
  
  Args that start with '--' (eg. --c-cw-exact) can also be set in a config file (camsa/run_camsa.ini or
  /camsa/logging.ini or specified via -c). The recognized syntax for setting (key, value) pairs is based on the
  INI and YAML formats (e.g. key=value or foo=TRUE). For full documentation of the differences from the 
  standards please refer to the ConfigArgParse documentation. If an arg is specified in more than one place, 
  then command line values override config file values which override defaults.


  -h, --help            show this help message and exit
  -c CONFIG, --config CONFIG
                        Config file path with settings for CAMSA to run with.
                        Overwrites the default CAMSA configuration file.
                        Values in config file can be overwritten by command line arguments.
  --c-cw-exact C_CW_EXACT
                        A confidence weight value assigned to oriented assembly points and respective exact assembly edges,
                        in case "?" is specified as the respective assembly point confidence weight.
                        DEFAULT: 1.0
  --c-cw-candidate C_CW_CANDIDATE
                        A confidence weight value assigned to semi/un-oriented assembly points and respective candidate assembly edges,
                        in case "?" is specified as the respective assembly point confidence weight.
                        DEFAULT: 0.75
  --c-merging-cw-min C_MERGING_CW_MIN
                        A threshold for the minimum cumulative confidence weight for merged assembly edges in MSAG.
                        Edges with confidence weight below are not considered in the "merged" assembly construction.
                        DEFAULT: 0.0
  --c-merging-strategy {greedy,maximal-matching}
                        A strategy to produced a merged assembly from the given ones.
                        DEFAULT: maximal-matching
  --c-merging-cycles    Whether to allow cycles in the produced merged assembly.
                        DEFAULT: False
  --version             show program's version number and exit
  -o O_DIR, --o-dir O_DIR
                        A directory, where CAMSA will store all of the produced output (report, assets, etc).
                        DEFAULT: camsa_{date}
  --o-merged-format O_MERGED_FORMAT
                        The CAMSA-out formatting for the merged scaffold assemblies in a form of CAMSA points.
  --o-subgroups-format O_SUBGROUPS_FORMAT
                        The CAMSA-out formatting for the merged scaffold assemblies in a form of CAMSA points.
  --o-conflicts-format O_CONFLICTS_FORMAT
                        The CAMSA-out formatting for the collapsed assembly points and their computed conflicts.
  --o-initial-format O_INITIAL_FORMAT
                        The CAMSA-out formatting for the non-collapsed assembly points and their computed conflicts.
  --c-logging-level {0,10,20,30,40,50}
                        Logging level for CAMSA.
                        DEFAULT: 20
  --c-logging-formatter-entry C_LOGGING_FORMATTER_ENTRY
                        Format string for python logger.

```

Preparing output
--