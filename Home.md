Welcome to the UBXPlugins wiki!

The sample UBXPlugin codes demonstrate how to build a library to be able to link with our UBX System.

The sample codes is a simple prepayment model, based on historical aging curve, s-curve, and seasonality of the CPR. See the tabs, A-Curve, S-Curve, and Seasonality tabs in the UBXPlugin.xlsx file. The corresponding text data are stored in acurve-all.txt, scurve-all.txt, and season-all.txt.

You can use 

`gmake -s acurve`

`gmake -s scurve`

`gmake -s season`

to generate the C++ data initialize statements from the *.txt files, and save them into the 

`UBXPf0113_0853-data.hpp`

file.

The actual model codes are in the 

`UBXPf0113_0853.hpp`
`UBXPf0113_0853.cpp`

which has less 100 lines of codes, using the C++11 features.




