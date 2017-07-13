Welcome to the SOA-Guard-Interval-Analysis wiki!

# Tutorial

Download the measurement files through the link <https://drive.google.com/open?id=0B_U-KjtJXXiqN1ZBOXpfdlB2Yjg/>, and extract them onto the desired path, hereby called _measurement path_.

The organization of the files within the Path should follow: _measurement path > SOA > span > Steady/Switched* > Switching technique** > Dados_.

*Absent within the _syncd_ characterizations;

**absent within Steady characterization.

## First Time Setup

Type the command _uiload_ on MatLab's Command Window, and use the menu to load the file _charinfo.mat_ of the characterization intended to analyze.

Check the content of _charinfo.root_, it should contain: `'E:\Projetos Colaborativos\chav-amo-SOA-prbs\`_SOA\span\...'_. Update the path, up until the SOA folder, to the _measurement path_.