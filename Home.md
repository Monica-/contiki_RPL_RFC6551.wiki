All this makes sense only after reading RFC6551!

You can choose options and select metrics and/or constraints (optional or mandatory) used in file _project-conf.h_.Just change and recompile.
 
There are two types fo metric composition:

**Lexicographic**
("#define LEXIC_COMPOSITION" uncommented)
Compares each metric; if lower than given threshold, compares next. 

**Additive**
("//#define LEXIC_COMPOSITION" commented)
Multiplies each metric by its weight and compares both paths.
With this one can be used "optional constraints" => if the difference of both paths is lower than "OPTIONAL_CONSTRAINTS_THRESHOLD" than optional constraints are verified.

For using a metric/constraint just uncoment its header and fill it like defined in RFC6551.

It **simulates de consumption of batteries**, so battery usage can be now a metric or constraint. The initial value can be changed in _project-conf.h_. Its default value is low for simulation of an hour. 

If you use flag STATISTICS in Makefile and save output printfs, with script-data.awk you'll get a text file with statistics of the simulation, ready to draw graphics (for ex. with Excel)