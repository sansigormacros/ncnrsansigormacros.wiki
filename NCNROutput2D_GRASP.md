The 2D ASCII GRASP output files of SANS data are of the format below. It is simply a dump of the detector pixels that may or may not have gone through any correction steps. What corrections have been applied to the data depend on what (if any) reduction steps were applied before exporting the file. The format is specifically designed for import into GRASP analysis software.

In each file there is a header of information describing the sample information (gleaned from the raw data file) and information about the processing steps that were taken to generate the reduced data file. The data is a comma-delimited array of detector counts (or corrected counts):
The 2D detector is a normal XY coordinate system when viewed from the neutron source. The array of data is written by rows (L -> R) and Top -> Bottom. The current detector is square, 128x128 pixels.

No errors are currently carried with the data.

(only a snippet of the file is shown here)

       'SILIC009.GSP'        '22-JAN-2008 02:39:11'        'RAW'     'SAn''ABC''A123'
     Silica 2 pct in D2O Scatt 1.3M                              
         300          7.63292E+06       0.00000E+00       3.38113E+06
     Cnt.Time(sec.)    Mon. Cnt.      Trans. Det. Cnt.  Tot. Det. Cnt.
         0.726         0.2   -1.00 '      '   -1.00 '      '      2      9  10.00
     Trans.      Thckns       Temp.           H Field         Table  Holder  Pos
         6.00         0.14           1   'ORNL  '           -5.00
     Wavelength &  Spread(FWHM)    Det.#  Type      Sample Rotation Angle
         1.33       20.00          106.80   64.59       50.80         0.0
     Sam-Det Dis.(m)   Det.Ang.(cm.)   Beam Center(x,y)  Beam Stop(mm)  Atten.No.
        5.000      1.0000E+04  0.0000E+00   5.000      1.0000E+04  0.0000E+00
     Det. Calib Consts. (x)           Det. Calib Consts. (y)
        50.00        3.00        5.47      '     F'   -1.00       -1.00
     Aperture (A1,A2) Sizes(mm)    Sep.(m)    Flip ON   Horiz. and Vert. Cur.(amps)
          0     0     0     0     0.000  0.000003  0.000000
      Rows        Cols       Factor   Qmin      Qmax
      Packed Counts by Rows (L -> R) and Top -> Bot
     121,62,120,70,67,91,77,86,78,66,84,61,67,87,63,93,83,86,72,89,71,103,50,69,82, 
     68,84,74,54,96,47,45,108,36,86,92,111,88,123,86,103,61,78,62,88,69,116,59,82,  
     19,57,52,88,57,70,71,103,66,65,71,77,55,81,64,84,30,100,52,117,80,74,67,104,52,
     93,67,101,51,93,58,150,79,89,128,124,97,128,113,136,81,113,103,122,114,94,91,  
     199,107,129,147,170,104,170,121,156,87,158,153,148,134,143,128,154,103,137,132,
     163,144,143,141,176,142,117,145,202,127,152,253,170,100,134,110,108,110,129,   