# The Medjed Optical design 🔬

![](media/optical_diagram.png)

## Detectors

The MEDJED system requires one camera imaging in the far red (~630nm) for autofocus. Another, identical (except for colour filter) unit can be fitted to do a colour map of the sample (separate from lithography mode). The current choice of camera is the [MER2-630](https://www.get-cameras.com/USB3.0-Camera-6.3MP-Color-Sony-IMX178-MER2-630-60U3C). These cameras feature a [SONY IMX178](https://s1-dl.theimagingsource.com/api/2.5/packages/publication/sensor-sony/imx178lqj/4d4192f0-bd23-5ca3-998f-044fa0ee88d8/imx178lqj_1.0.en_US.pdf) sensor, which has the following key specs

* 2.4um pixel size
* 3096 x 2080 pixels (6.4 Mpix)
* Sensing area: 7.43mm x 4.99mm (diagonal 8.92mm)

We want to ensure that our projected image fits within the imaging circle ('field number') of the objective (otherwise we would get vignette or corners cut off). Lets assume a 2mm field number (fn) for our objective. Better to be a bit conservative as the performance will be worse the further the rays stray from optical axis.

We would then need a focal length ratio (i.e. magnification) for the `F_tube/F_obj = D_sensor/D_fn = 8.9/2 = 4.45`. With a typical focal length of 16mm for an objective, the focal length of the tube lens would be around 70mm.