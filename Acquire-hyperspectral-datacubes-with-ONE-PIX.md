Introduction
------------

The ONE-PIX is an imager based on compressive sensing techniques. With this implementation, you will be able to sample Fourier or Hadamard spatial frequency domains. This can be done using the methods of the API or the application ONE-PIX_app.py.


ONE-PIX_app Acquisition tab
------------------------------
After running the ONEPIX_app.py script, the application is displayed directly on the acquisition tab of the datacubes as shown below:

<p align="center">
<img src="https://github.com/PhotonicsOpenProjects/ONE-PIX/blob/main/ONE-PIX_soft/imgs/ONEPIX_app_acquisition_tab.png" width="600" >
</p>

The first action to perform is to select and connect your spectrometer and an imaging method (FourierSplit/FourierShift/Hadamard,...).

Two acquisition modes are available with this interface.
Firstly, the Simple mode allows users to enter only the desired spatial resolution and then press the Acquire hypercube button to start a measurement.
On the other hand, the expert mode allows to set the integration time of the spectrometer and the display time of the patterns in addition to the desired spatial resolution. To do so, you can use the button "Display test pattern" to display a Fourier pattern representing the mean intensity your spectrometer will be able to measure. Then the button "Acquire spectrum" allows to capture and display the associated spectrum. 

Once the Acquire Hypercube button is pressed, an estimated measurement time is displayed for user acceptance. 
After the end of a measurement, the datacube is reconstructed and an RGB reconstruction is displayed in the main display of the tab as shown below.

<p align="center">
<img src="https://github.com/PhotonicsOpenProjects/ONE-PIX/blob/main/ONE-PIX_soft/imgs/ONEPIX_app_acquisition_tab_rgb.png" width="600" >
</p>

A slider allows to switch this display between the spatial frequency domain and the RGB image of the measured datacube.


An other option for more advanced uses is to execute the script "ONEPIX_acquisition.py" after setting all the parameters in the json file "acquisition_param_ONEPIX". Then a second script "ONEPIX_reconstruction.py" allows to load datacubes and enables you to play with the data as you wish.