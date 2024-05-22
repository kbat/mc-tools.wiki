This section describes how to use the FLUKA-related tools. We will use `$FLUPRO/exfixed.inp` as the input file example.

Copy it in an empty folder and run:
> $FLUTIL/rfluka -N0 -M5 exfixed.inp

As expected, it will produce output files from 5 runs with different seeds. We can use the `fluka2root` script which will run the standard FLUKA utilities to merge the data files from different runs and then it will convert results into a single ROOT file:
> fluka2root exfixed.inp

This should produce the `exfixed.root` file with TH2 and TH3 histograms for the USRBIN, USRBDX and USRTRACK estimators.
You can plot and analyse them with standard ROOT tools.
[This script](https://github.com/kbat/mc-tools/blob/master/mctools/fluka/examples/exfixed.C) shows some examples how to plot these histograms.

If you run multiple input files with different random seeds, `fluka2root` can average over all data by specifying the corresponding input files in the argument list:
> fluka2root files*.inp

The `fluka2root` script does not support the free format FLUKA input. 