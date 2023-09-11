## component list 


|component  | model| 
 |--- | --- |
|Rasberry pi board | 4B with 8Go RAM| 
spectrometer | <ul><li>ocean insight compatible with sea breeze</li><li>avantes</li><li>to implement other brand  see [here]()</li></ul>  | 
Optics  | <ul><li>[thorlabs optical divergent LC1715-ML lens ](https://www.thorlabs.com/newgrouppage9.cfm?objectgroup_id=9709&pn=LC1715-ML) </li><li>[thorlabs SM1M30 optical tube](https://www.thorlabs.com/thorproduct.cfm?partnumber=SM1M30) </li><li>[thorlabs threaded SMA support](https://www.thorlabs.com/thorproduct.cfm?partnumber=SM1SMA#ad-image-0)  </li><li>600µm core multimodal optical fiber </li> |
video projector | Viewsonic PA503X|
RGB camera| Module camera V3 with CSI cable >300mm|

## ONE-PIX box production parts step

### MDF production parts 

The ONE-PIX box is made of 6 sides and work under the principle of nested boxes.

<p align="center">
<img src="https://github.com/PhotonicsOpenProjects/ONE-PIX/blob/main/imgs/hardware_production/mdf.png" alt="MDF parts" width="300"/>
</p>

The machining of the sides is made by laser cutting of 3mm ticks MDF board. The easiest way to have
access to a laser cutter is to go to the [nearest fablab](https://www.makery.info/labs-map/). 

plan of sides can be found [here]().


- Call and book one-hour time on the nearest fablab
- Save all cutting plan on your usb key
- Go to the fablab with your key to cut the 6 sides of the ONE-PIX kit box

> [!WARNING]  
> Before using laser cutter in your fablab just talk with fabmanagers for help and learn the using
modality of the laser cutter

### 3D printing of components fixations and aerations

There is seven pieces to 3d printed. 3 of them are aeration to fix on the ONE-PIX kit box and others
are components fixation parts.STL files for the 3d printing can be found [here]()

<p align="center">
<img src="https://github.com/PhotonicsOpenProjects/ONE-PIX/blob/main/imgs/hardware_production/3d_print.png" alt="3d printed parts" width="300"/>
</p>


- Download stl files in this [folder]()
- Slice each part with your favorite slicer
- 3D prints all the pieces

## ONE-PIX assembly step


Firstly, it is necessary to assemble the sides of the box. 
These must be arranged as below: For assembly, simply position 
one face in relation to the other with a tangle of slots then tap with a mallet 
(without too much force) until the nesting in abutment.


<p align="center">
<img src="https://github.com/PhotonicsOpenProjects/ONE-PIX/blob/main/imgs/hardware_production/gif_mdf_assembly.gif" alt="mdf part assembly" width="300"/>
</p>

In a second step after the assembly of the MDF parts, 
it is necessary to fix the ventilation parts printed in 3d on the box using M3 screw and  nuts

<p align="center">
<img src="https://github.com/PhotonicsOpenProjects/ONE-PIX/blob/main/imgs/hardware_production/gif_3dprint_assembly.gif" alt="mdf part assembly" width="300"/>
</p>

After fixing the air vents, it is necessary to mount and fix the components in the one pix box

- You must start by attaching the video projector to the underside with M4 screws.
- Then you have to fix the spectrometer on its support then everything on the left side of the box
- Fix the Raspberry pi on its support with M2.5 screws then fix everything on the rear side of the box with M3 screws
- Fix the RGB camera on its support with M2 screws then fix everything with M3 SCREWS on the front of the box
Secure the optical tube support to the front using M6 screws and nuts

<p align="center">
<img src="https://github.com/PhotonicsOpenProjects/ONE-PIX/blob/main/imgs/hardware_production/gif_component_assembly.gif" alt="components assembly" width="300"/>
</p>

## ONE-PIX wiring 

<p align="center">
<img src="https://github.com/PhotonicsOpenProjects/ONE-PIX/blob/main/imgs/hardware_production/wiring_schematics.PNG" alt="wiring_schematics" width="500"/>
</p>

- Connect the wire raspberry pi camera on the raspberry pi board
- Connect once end of the optical fiber on the spectrometer and the other to the
optical tube
- Connect the HDMI end to the connector of the video projector at the back side. Pass
the mini HDMI end thought the cable windows at the bask side and plug it in the
HDMI11 port of the raspberry pi.
- Pass the spectrometer usb cable end through the cable window as the back side of
the box and plug in the usb2.0 port of the raspberry pi
- Pass the usbc raspberry pi alimentation end by the cable windows at the back side of
the box and plug in to the raspberry pi
- Plug the C13 cable on the video projector 