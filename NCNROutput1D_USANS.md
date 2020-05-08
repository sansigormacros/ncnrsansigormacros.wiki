The 1D output files of reduced USANS data are of the format below. There is a header of information describing the sample information (gleaned from the raw data file) and information about the processing steps that were taken to generate the reduced data file. The data is in a 6-column format where the 6 columns are:

1. q (1/Angstrom)
1. I(q) (1/cm)
1. standard deviation of I(q) (1/cm)
1. (-1)dQv, the slit height (1/Angstrom)
1. (-1)dQv, the slit height (1/Angstrom)
1. (-1)dQv, the slit height (1/Angstrom)

Note that the (-) sign on the slit height in column 6 is used as a flag for the data reduction program to recognize slit-smeared rather than pinhole data. Columns 5 and 6 are dummy placeholders.

In the XML export of USANS data, dQv is reported as a positive value.

(only a snippet of the file is shown here)

    COR FILES: latss001.bt5,latss002.bt5,latss003.bt5,latss004.bt5,latss005.bt5,latss006.bt5
    CREATED: Fri, Jun 27, 2014 at  7:35:49 AM
    LABEL: latss  latex particles 0.5micron diameter in D2O s
    EMP FILES: latmt001.bt5,latmt002.bt5,latmt003.bt5,latmt004.bt5,latmt005.bt5
    Ds = 0.1 cm ; Twide = 0.81724 ; Trock = 0.72576
    SAM PEAK ANGLE: 0.0049195 ; EMP PEAK ANGLE: -0.092951
    EMP LEVEL: 0.76 ; BKG LEVEL: 0.62
         4.4127e-05         4274.69         92.7232          -0.117          -0.117          -0.117
         4.9677e-05         4340.47         87.3808          -0.117          -0.117          -0.117
         5.5227e-05         4484.11         85.2545          -0.117          -0.117          -0.117
         6.0777e-05         4363.92         82.7296          -0.117          -0.117          -0.117
         6.6327e-05         4498.32         82.6945          -0.117          -0.117          -0.117
         7.1877e-05         4358.58          80.954          -0.117          -0.117          -0.117
         7.7427e-05         4527.06         82.0908          -0.117          -0.117          -0.117
         8.2977e-05         4451.86         81.1795          -0.117          -0.117          -0.117
         8.8527e-05         4339.33         80.0632          -0.117          -0.117          -0.117
         9.4077e-05          4260.7         79.1494          -0.117          -0.117          -0.117
         9.9627e-05         4379.44         80.0377          -0.117          -0.117          -0.117
        0.000105177         4226.56         78.5661          -0.117          -0.117          -0.117
        0.000110727         4321.83         39.9567          -0.117          -0.117          -0.117
        0.000121827         4281.01         39.5425          -0.117          -0.117          -0.117
        0.000132927         4266.11         39.4164          -0.117          -0.117          -0.117