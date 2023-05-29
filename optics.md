# The Medjed Optical design 🔬

![](media/optical_diagram.png)

## Detectors

The MEDJED system requires one camera imaging in the far red (~630nm) for autofocus. Another, identical (except for colour filter) unit can be fitted to do a colour map of the sample (separate from lithography mode). The current choice of camera is the [MER2-630](https://www.get-cameras.com/USB3.0-Camera-6.3MP-Color-Sony-IMX178-MER2-630-60U3C). These cameras feature a [SONY IMX178](https://s1-dl.theimagingsource.com/api/2.5/packages/publication/sensor-sony/imx178lqj/4d4192f0-bd23-5ca3-998f-044fa0ee88d8/imx178lqj_1.0.en_US.pdf) sensor, which has the following key specs

* 2.4um pixel size
* 3096 x 2080 pixels (6.4 Mpix)
* Sensing area: 7.43mm x 4.99mm (diagonal 8.92mm)

We want to ensure that our projected image fits within the imaging circle ('field number') of the objective (otherwise we would get vignette or corners cut off). Lets assume a 2mm field number (fn) for our objective. Better to be a bit conservative as the performance will be worse the further the rays stray from optical axis.

We would then need a focal length ratio (i.e. magnification) for the `F_tube/F_obj = D_sensor/D_fn = 8.9/2 = 4.45`. With a typical focal length of 16mm for an objective, the focal length of the tube lens would be around 70mm.

## Objective selection

Lets take Olympus Plan N 10X 0.25NA with effective focal length 18mm.

## Tube lens for DMD

We want the entire DMD to cover the image circle of the objective lens (2.2mm). With the diagonal of the DLP300s (7.93mm)  that means we would need a magnification ratio of 3.6 or greater. Anywhere between 4 and 5 might be good. By increasing the mag we avoid using the corners of the image circle, which will have lower resolution, at the cost of exposing a smaller area in a single exposure.

If we choose an 80mm doublet lens as tube lens we would get magnification 80/18 = 4.4. Our projected image circle for the DMD would be 1.78; comfortably within the image circle of the objective.

The projected 'pixel size' of the DMD (5.4um on DLP300s) would be scaled by the same amount and be ~1.23um. So we could make [superpixels]() of ~5x5um by combining 4x4 pixels. This would leave us with an effective pixel resolution of 1280x720 --> 320x180. 

> Alternatively one could opt for a 2x2 superpixel strategy at ~2.5x2.5um pixel size and get 640x320 effective pixels per exposure field. But with increased resolution comes increased r̶e̶s̶p̶o̶n̶s̶i̶b̶i̶l̶i̶t̶y̶  requirements on the defocus accuracy. 

### Tube lens for cameras

We want to Nyquist sample the objective with our detector. It has NA of 0.25, so a resolving power of the objective is ~0.61*400(nm)/0.25 ~ 1000nm. So we need to ensure the 'projected' pixel size of our sensor is 1000/2 = 500nm or smaller. The Sony IMX178 has a pixel size of 2.4um so we would need a demagnification of 2.4/0.5 = 4.8 =~ 5.

The demagnification is equal to the ratio of focal lengths (since we have an infinity setup). So we would need a focal length of about ~18*5 = 90mm. 

We can only get 100 or 80mm. 80mm is not quite Nyquist sampled, but will be okay for e.g. red wavelengths and in the corners so it is not too bad. Let's go with 80mm as that matches the tube lens for the DMD.

Finally, we need to check if we would get any vignetting (i.e. does the image circle from the lens at that mag cover the entire sensor?) The image circle of the Olympus Plan N is 2.2mm. At f=80/f=18 that 2.2mm circle becomes a ~9.7mm circle at the sensor. The IMX178 has a diagonal of 8.92mm, so we will cover the sensor. Even the 80mm would cover the sensor, but we would be imaging close to the edge of the image circle of the lens, with probably a lot of softness.  

If we run the numbers more in line with what we did with the DMD: the 8.92mm sensor diagonal with a 800mm tube lens will use 8.92/(80/18) = 2.0mm image circle. This is good because it means we we will 'see' slightly more than the DMD projection area, meaning we could see the entire projected pattern on camera (assuming we have some kind of fluorescent substrate). This will be useful for performance evaluation and general calibration.

### Tube lens for Mapping Camera

We would ideally like to focus the output of our light tunnel in the back focal plane of our objective lens.

The back focal plane lies 25-18 = 7mm below the main 90deg mirror. The total path is

* 7mm (back focal plane distance to main 90deg mirror)
* 38mm (main 90deg mirror to mapping mirror)
* 36mm (mapping mirror to mapping beam splitter)