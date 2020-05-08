The 1D output files of desmeared USANS data are of the format below. There is a header of information describing the sample information (gleaned from the raw data file) and information about the processing steps that were taken to generate the reduced data file. The data is in a 6-column format where the 6 columns are:

1. q (1/Angstrom)
1. I(q) (1/cm)
1. standard deviation of I(q) (1/cm)
1. standard deviation in q of the resolution (1/cm)
1. mean q-value for the resolution (1/Angstrom)
1. beam stop shadowing factor (=1 if no shadowing effect)

Note that the 3 columns of resolution information have been artificially set to values that are appropriate for "perfect" un-smeared data, since this is desmeared data and presumably suffers no resolution effects.

(only a snippet of the file is shown here)

    Macintosh HD:Users:srkline:Data:Test USANS Data:USANS_test_data:Latex_SS:BT5Data:latss_cor.dsm
    Chi^2 = 0.996612   PowerLaw m = -5.17   Iterations = 50
    0 box smooth passes and 0 smoothing spline passes
    CREATED: Fri, Jun 27, 2014 at  7:37:24 AM
         4.4127e-05          578150         12540.8      4.4127e-07      4.4127e-05               1
         4.9677e-05          624698         12576.2      4.9677e-07      4.9677e-05               1
         5.5227e-05          741354         14095.1      5.5227e-07      5.5227e-05               1
         6.0777e-05          646884         12263.4      6.0777e-07      6.0777e-05               1
         6.6327e-05          759706           13966      6.6327e-07      6.6327e-05               1
         7.1877e-05          649198         12057.9      7.1877e-07      7.1877e-05               1
         7.7427e-05          793147         14382.4      7.7427e-07      7.7427e-05               1
         8.2977e-05          738364           13464      8.2977e-07      8.2977e-05               1
         8.8527e-05          654601         12077.8      8.8527e-07      8.8527e-05               1
         9.4077e-05          597874         11106.5      9.4077e-07      9.4077e-05               1
         9.9627e-05          693343         12671.4      9.9627e-07      9.9627e-05               1
        0.000105177          581135         10802.5     1.05177e-06     0.000105177               1
        0.000110727          654499         6051.05     1.10727e-06     0.000110727               1