#Measurement principles

Two measurement strategies are currently implemented in the ONE-PIX. The FIS (Fourier domain integral scanning) method is used to measure complete scene hypercubes. And the HAS (Homogeneous Area Scanning) method makes it possible to measure the spectra of homogeneous areas of the scene.

to see the implementation of these two techniques in video go [here](https://www.youtube.com/watch?v=P0_qZjTmlSg)

## FIS method

<p align="center">
<img src="measure_principle/FIS_principle.png" alt="FIS_principle" width="600"/>
</p>

The FIS measurement method is based on the principle of [single-pixel imaging](https://github.com/PhotonicsOpenProjects/ONE-PIX/wiki/1.-Theory#single-pixel-imaging-theory). The video projector from the ONEPIX kit will project structured light patterns onto the scene. For each of them a spectrum measurement will be carried out by the spectrometer. The synchronization of the spectrometer measurements and patterns projections  is ensured by the Raspberry pi card. It also ensures the reconstruction calculus of the hypercube from successive measurements of the spectrometer.

to quickly launch a FIS measurement see [here]().For more information about the measurement interface see [ici](https://github.com/PhotonicsOpenProjects/ONE-PIX/wiki/3.-FIS-measurement-method#fis-%20expert-interface)
 
This interface has been designed to easily integrate community developments.
in fact it is possible to implement new spectrometer models (more information [here]()) or new horthogonal pattern bases (more information [here]())


## HAS Method 

<p align="center">
<img src="measure_principle/HAS_principle.png" alt="FIS_principle" width="600"/>
</p>


The HAS method allow to measure spectra of homogeneous spatial areas of the scene.

the measurement steps are as follows:

- An RGB image of the scene is acquired with the ONE-PIX kit camera.
- The image is then segmented with an algorithm hosted on the Rapsberry pi in order to create masks
- These masks are projected onto the scene
- For each projection the spectrometer makes a measurement

Thus the resulting measurement is a segmented image with a spectrum for each segment.

To launch a measurement with the HAS method it is possible to use the [HAS interface]().

Currently two segmentation algorithms are implemented.

- an unsupervised segmentation algorithm based on the Kmeans method carried out on the RGB image converted to LAB.
- a manual sgementation algorithm based on the github repo of [labelme](https://github.com/wkentaro/labelme.git).






