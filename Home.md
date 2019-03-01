# UBXPlugins: Your Way to Compute Your Own Values Efficiently

## About UBX and UBXPlugins

UBX is a massively parallel data analytic system developed by KDS Global, LLC (KDS). It's used to too power the MBS (Mortgage Backed Securities) analytical database used by [CPR & CDR Technologies, Inc. (CPR&CDR)](http://www.cprcdr.com) and [KDS](http://www.kdsglobal.com).

The system is written in C++ and uses KDS' sorter to index all data fields for maximal runtime efficiency and flexibility.

The UBXPlugins allow user to compile their proprietary (C++) codes to be linked into our system in the form of compiled library.

The benefits are several folds:

1. allow user to compute anything, such prepay models, proprietary M2M LTV's, etc, while protecting end user's intellectual properties
2. very high performance, being C++ based
3. access to the vast amount of raw, intermediate, and computed values of MBS data in our database, on-the-fly, to compute their own values

Once linked into UBX system, the user defined value is computed for each data record, i.e. a loan or pool, in the cohort when user run ad-hoc queries on [CPR&CDR](http://www.cprcdr.com) and [KDS](http://www.kdsglobal.com) websites.

## Steps to Create a New UBXPlugin Function

The new function has a unique name composed of two parts: 
1. The function signature designation, e.g., UBXPf0113 in UBXPf0113_0853. Each character after the UBXP has the following meaning, UBXPfosif
* "f": a function returning a floating point number
* o: number of input object argument, zero in the case of "UBXPf0113"
* s: number of string arguments, 1 in the case of "UBXPf0113"
* i: number of integer arguments, 1 in the case of "UBXPf0113"
* f: number of floating point arguments, 3 in the case of "UBXPf0113"

2. The uniquely assigned function ID, a 4 character alpha-numeric string, "0853" in the case of "UBXPf0113_0853"

So the first step to decide on the name of the function. For the case of M2M LTV, since the LTV is computed for each loan by its state (string), origination date (integer), current date (integer), original LTV (floating point), and factor (floating point), the function signature would be UBXPf0122. Then an arbitrary function ID can be selected, e.g., "3280". So the complete function name would be "UBXPf0122_3280".

Next, check the UBXPlugins.hpp, and add the interface class, if needed:

`class UBXP0122
{
public:
    virtual double fCalc(const string& sInput, int iInput1, int iInput2,
                         double fInput1, double fInput2) const = 0;
};`

The last step is to inherit the UBXP0122 class in your new UBXPf0122_3280.hpp file, and implement your own function.

## A Simple Prepayment Model

The sample UBXPlugin codes, **UBXPf0113_0853**, demonstrate how to build a library to be able to link with our UBX System.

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

## Market-to-Market LTV (M2M LTV)

Another perfect UBXPlugin application would be the computation of M2M LTV, using user's own HPI embedded in the compiled library. 

In this case, the HPI (or HPA) is built into the library, in a way very similar to the aging curve data embeded in the `UBXPf0113_0853-data.hpp` file of the sample prepayment model.

The M2M LTV formula is then implemented as 

`fCalc(LTVKey, OrigMonth, AsofMonth, OrigLTV, Factor) = Factor * OrigLTV * HPI[LTVKey, OrigMonth] / HPI[LTVKey, AsofMonth]`

where 

* Factor is the ratio of UPB of a loan or average loan size of a pool at AsofMonth over OrigMonth
* LTVKey is lookup key for the HPI data, such as state or MSA
* OrigMonth and AsofMonth are the original and current months, integers in YYYYMM format
* OrigLTV is the LTV at OrigMonth






