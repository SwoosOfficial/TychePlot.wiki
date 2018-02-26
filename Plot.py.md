This class is parent to every Plot file of TychePlot.
Thus any parameter present will also be applyable to the child scripts.

# Constructor:

* Required Input parameters:
    - name:
         + Type: `String`
         + The name is used for the filename of the output file (if not given specifically)
    - fileList:
         + Type: `List` or `Tuple`
         + Format: `[[sample_A_measurement_1_filename,sample_A_measurement_2_filename],[sample_B_measurement_1_filename,sample_B_measurement_2_filename]]`
         + The fileList has to be a list or tuple with the raw data filenames.
         + The fileList has to be nested where the elements of fileList are list of datafilenames of the same sample (the average will be calculated based on the sublists).

* Optional Input parameters:
    - fileFormat:
         + Type: `Dictonary`
         + Default: `{"separator":"\t", "skiplines":1}`
         + The fileformat dictionary contains data which will be passed to the [Filereader.py](Filereader.py) script
         + Most frequent Keys: `separator, skiplines`
    - showColTup:
         + Type: `Tuple`
         + Default: `(2,3)`
         + Format: `(showColumn_leftAxis,showColumn_rightAxis)`
         + This tuple declares which columns of the data should be showed in the Plot.
         + Zero means do not show that axis (only for valid for right axis; left axis is obligatory).
    - xLim:
         + Type: `Tuple`
         + Default: `None`
         + Format: `(lower_xLimValue,upper_xLimValue)`
         + This tuple declares limits for the x Column **after** data processing (at the end of `processData()`).
         + abstract only for use in child classes.

    - xLimOrig:
         + Type: `Tuple`
         + Default: `None`
         + Format: `(lower_xLimValue,upper_xLimValue)`
         + This tuple declares limits for the x Column **before** data processing (at the start of `self.processData()`).
    - yLim:
         + Type: `Tuple`
         + Default: `None`
         + Format: `(lower_xLimValue_leftAxis,upper_xLimValue_leftAxis)` or `((lower_xLimValue_leftAxis,upper_xLimValue_leftAxis),(lower_xLimValue_rightAxis,upper_xLimValue_rightAxis))`
         + This tuple declares limits for the (respective) y-Axes.
    - scaleX:
         + Type: `Float`
         + Default: `1`
         + This value defines the scaling of the figure's size including its linewidths (mostly every rcParam of matplotlib; see `_scaleRCParams()`)
    - customFontsize:
         + Type: `Tuple`
         + Default: `None`
         + Format: `(generalFontsizeInPt,axesLabelFontsizeInPt,legendFontsizeInPt,xTickFontsizeInPt,yTickFontsizeInPt)`
         + This tuple overrides the default fontsizes if not None





