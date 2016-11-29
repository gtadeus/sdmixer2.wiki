Open source software for 2D/3D multicolor single molecule localization-based super-resolution microscopy

# Introduction
 
Spectral demixing (SD) offers multicolor single molecule localization microscopy (SMLM) with low crosstalk and without registration errors and chromatic aberrations. Here, we describe ‘SDmixer’, a versatile open-source software tool that enables any laboratory to perform rapid SD-based SMLM. SDmixer is based on a C++ code and runs on both Windows and Linux platforms. A graphic user interface (GUI) allows users to perform 2D or 3D spectral demixing on image stacks from any SML software (natively from rapidSTORM) and to reconstruct the super-resolved multicolor TIFF images with flexible output options.

The experimental system and concept of spectral demixing (SD) has been described previously (Lampe A. et al. Biol. Cell 2012; Lampe A. et al. Meth. Appl. Fluor. 2015). Here, we provide a detailed documentation on how to use the SDmixer, including notes on important aspects and suggestions for starting parameters. The software tool SDmixer was developed by G. Tadeus at  the  Freie  Universität  Berlin  and  the  Leibniz  Institut für  Molekulare Pharmakologie  Berlin  in C++ using the cross-platform framework Qt. 

# Input file properties 
 
SDmixer reads space separated text file  containing the lists of localizations with one localization per line.

## Loading rapidSTORM localization files
SDmixer is natively capable of reading files obtained with the super-resolution localization software rapidSTORM (Wolter et al. Opt. Exp. 2014). 
 
rapidSTORM can be downloaded here:
http://www.super-resolution.biozentrum.uni-wuerzburg.de/research_topics/rapidstorm/

## Loading non-rapidSTORM localization files 
White space separated files created with any other localization software such as the popular QuickPALM (Henriques et al., Nat Meth. 2010) can be used as input files as well. In this case the user must specify the columns as described in the Section Expert Settings and Alternative XML header. 

# Input Data

![](https://github.com/gtadeus/sdmixer2/blob/master/doc/images/dual_view_SD-dSTORM.jpg)

# File Format