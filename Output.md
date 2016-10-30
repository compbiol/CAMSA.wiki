On each execution CAMSA generates multiple files in the directory specified as ``output`` with a flag ``-o`` in the command line invocation. If no ``output`` directory name is given, it is automatically named as ``camsa_{date}``. The structure of the output directory is shown below:

    .output\
    +-- input
    |  +-- camsa_config.txt
    |  +-- as1.camsa.points
    |  +-- as2.camsa.points
    |  +-- ...
    +-- libs
    |  +-- js
    |  |  +-- xx.js
    |  +-- images
    |  |  +-- xx.png
    |  +-- fonts
    |  |  +-- xx.ttf
    |  +-- css
    |  |  +-- xx.css
    +-- comparative
    |  +-- subgroups
    |  |  +-- group1.camsa.points
    |  |  +-- group2.camsa.points
    |  |  +-- ...
    |  +-- collapsed.camsa.points
    |  +-- original.camsa.points
    +-- merged
    |  +-- merged.camsa.points
    +-- report.html

####input

* ``camsa_config.txt``: is a plain text file with the humanly readable dump if the multilayered configuration with which CAMSA was executed in this particular experiment.
* ``asx.camsa.points``: all the unchanged input files, that were submitted to CAMSA

####libs

* ``xx.js``: JavaScript library files required for a proper work of the interactive HTML report
* ``xx.png``: images utilized in the interactive HTML report
* ``xx.ttf``: font files required for a proper work of the interactive HTML report
* ``xx.css``: CSS files required for a proper work of the interactive report

####comparative
* ``groupx.camsa.points``: a set of assembly points that were reported by all of the assemblies in the specified group. These points are never mentioned in any of the subgroups of ``groupx``. ``groupx`` part of the filename is comprised of assembly names (that constitute the group) separated by ``.``.
* ``original.camsa.points``: a set of all of the assembly points in all of the input assemblies with assigned original assembly points ids.
* ``collapsed.camsa.points``: a set of all unique assembly points in all of the input assemblies, with assigned collapsed ids, a reference to the original points ids, that each collapsed point is comprised of, as well as with the information about all the conflicts, that each collapsed assembly point (and consequently all the original assembly points that this one is comprised of) assembly is involved in.

Report.html
--
An interactive HTML, JavaScript, CSS powered document, that contains the information about all the comparative metrics, computed for the input assemblies as well as for individual assembly points. 

Report consists of 5 section:

* per assembly overview
* grouped assemblies overview comparison
* individual assemblies
* aggregated assembly points
* visualization of SAG, corresponding to a (sub)set of assembly points

