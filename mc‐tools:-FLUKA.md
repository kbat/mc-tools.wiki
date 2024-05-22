This section describes how to use the FLUKA-related tools.

Copy `$FLUPRO/exfixed.inp` into an empty folder and run:
> $FLUTIL/rfluka -N0 -M5 exfixed.inp

As expected, this generates output files from 5 runs with different random seeds. We can use the `fluka2root` script to convert them into a ROOT file. First, `fluka2root` will call the standard FLUKA utilities to merge the data files, and then it will convert the merged files into a single ROOT file:
> fluka2root exfixed.inp

This produces the `exfixed.root` file with TH2 and TH3 histograms for the USRBIN, USRBDX and USRTRACK estimators defined in `exfixed.inp`:
```
KEY: TH3F     piFluBin;1      PIONS#pm`
KEY: TH3F     Edeposit;1      ENERGY`
KEY: TH2F     piFluenUD;1     PIONS#pm fluence #diamond reg 3 #rightarrow 4 #diamond 400 cm^{2}
KEY: TH2F     piCurrUD;1      PIONS#pm current #diamond reg 3 #rightarrow 4 #diamond 400 cm^{2}
KEY: TH1F     piFluenU;1      PIONS#pm #diamond reg 3 #diamond 1000 cm^{3} #diamond 0.001 < E < 50 GeV
KEY: TH1F     piFluenD;1      PIONS#pm #diamond reg 4 #diamond 1000 cm^{3} #diamond 0.001 < E < 50 GeV
```

You can plot and analyse them with standard ROOT tools.
[This script](https://github.com/kbat/mc-tools/blob/master/mctools/fluka/examples/exfixed.C) shows some examples how to plot these histograms.

If you run multiple input files with different random seeds, `fluka2root` can average over all data by specifying the corresponding input files in the argument list:
> fluka2root files*.inp

The `fluka2root` script does not support the free format FLUKA input. 