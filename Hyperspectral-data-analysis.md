Datacubes analysis
--------------------

Once datacubes have been measured, they are saved in ENVI format. These data are raw and need to be analysed to uncover information of significance. 
The easiest way to quickly analyse your data is to use the second tab of the application "ONEPIX_app.py" of which the interface is shown below:

<p align="center">
<img src="https://github.com/PhotonicsOpenProjects/ONE-PIX/blob/main/ONE-PIX_soft/imgs/ONE-PIX_app_hypercube_analysis.png" width="600" >
</p>

After loading the data with the "Load data" button, different actions are possible to analyse datacubes.

• On the right side of the interface, it is possible to measure a user-defined number of spectra from the datacube with the "Draw spectrum" button and the associated entry. A window displaying the RGB image opens and allows the user to click on the pixels whose spectra they wish to view.

• The Normalisation button  is used to perform a relative reflectance normalisation with respect to the average of a user-selected area of pixels in the image. A window opens and allows you to select the two opposite corners of an area of the hypercube. In order to normalise the hyperspectral data correctly, it is advisable to use calibrated reflectance surfaces to perform further normalisation.

• Clustering button allows to realize classification of the hypercube using kmeans algorithm on principal component of the principal components analysis. To learn more see [here](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html).

• Smoothing button allows to smooth spectra of a whole hypercube using Savitzky-Golay filter. See more [here](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.savgol_filter.html).

• Finally, it is possible to save hyperspectral data using button. RGB images, clustered images and spectra can be directly saved using diskette icons of graphical areas and or from their matplotlib window.