Welcome to the SOA-Guard-Interval-Analysis wiki!

# Tutorial

Download the measurement files through the link <https://drive.google.com/open?id=0B_U-KjtJXXiqLTlmTlRtVm1ORE0>, and extract them onto the desired path, hereby called _measurement path_.

The organization of the files within the Path should follow: _measurement path > SOA > span > Steady/Switched* > Switching technique** > Dados_.

*Absent within the _syncd_ characterizations;

**absent within Steady characterization.

## First Time Setup

Type the command _uiload_ on MatLab's Command Window, and use the menu to load the file `charinfo.mat` of the characterization intended to analyze.

Check the content of `charinfo.root`, it should contain: `'E:\Projetos Colaborativos\chav-amo-SOA-prbs\`_SOA\span\...'_. Update the path, up until the SOA folder, to the _measurement path_.

Now that `charinfo.root` is updated, use the command `uisave('charinfo')` to update the file you loaded on the first instruction.

## Running the Script

Load the main script, the `SOA_GI_Analysis.m` file. If the function `char_config` is having troubles (it has happened to have issues loading the uibuttons `UserData`, probably due to Matlab versions divergences), set the variables manually. Example: `tech = 'pisic'; bits = 4; bias = 0.08; deg = 1.2;`

## Filters Results

The file `BERxGI` compiles the results from all the characterization. The structure follows:

`BERxGI{S,ib,T+1,ibits}`

The input `S` stands for span:

1. 25 km of SSMF;
2. 25 km of NZD fiber;
3. 50 km of NZD fiber;
4. 75 km of NZD fiber;
5. 25 km of NZD fiber with Dispersion Compensation Module;
6. 50 km of NZD fiber with Dispersion Compensation Module;
7. 75 km of NZD fiber with Dispersion Compensation Module.

The `ib` input defines the polarization current:

1. 80 mA;
2. 100 mA;
3. 120 mA.

The `T+1` input defines the switching technique:

1. Step;
2. PISIC;
3. MISIC.

The `ibits` defines the duration of the pre-impulse, in the case of a complex switching technique:

1. 160 ps (or 0 ps, in the step case);
2. 320 ps;
3. 640 ps.