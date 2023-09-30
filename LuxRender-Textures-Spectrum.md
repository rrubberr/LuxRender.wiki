# Spectrum Textures

The color of a light source or object depends on the wavelength of the light, or the combination of wavelengths at which a light source emits light. Although most light sources emit light at a continuous range of frequencies and our eyes are sensitive to a number of different frequencies, we still perceive the light as if it had a single frequency. This means multiple different spectral characteristics can result in the same color sensation.

When light sources illuminate surfaces, the resulting perceived color depends on the spectral distribution of both the light source and the surface. Because spectral characteristics can not be represented in an RGB image, LuxRender provides a number of additional ways to specify the spectrum of light sources.

## Blackbody

By indicating a color temperature, LuxRender will use the spectral distribution of a Blackbody. This is useful for for example light bulbs (2800-3300K), candles (1850K) and the sun (5000-6500K).

![Colour_temperature](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/ef85c218-3634-42ff-aa67-e684d77c81c5)

_A range of color temperatures. The middle lamp has a color temperature of 6500K._

## Equalenergy

This experimental spectrum uses a sine wave. Its practical use is limited.

## Frequency

This experimental spectrum uses a sine wave. Its practical use is limited.

## Gaussian Spectrum

The Gaussian spectrum uses a Gaussian distribution. It is defined by a frequency (in nanometers) and the standard deviation of the bell curve. The latter controls the width of the curve; low values result in saturated colors while higher values result in less saturated tones. There is also an "energy" value which will determine how much of the incoming energy is reflected/transmitted/emitted.

So in a sense, this is a fancy HSV color selector, where wavelength = hue, width = saturation, and energy = value. The Gaussian texture is generally the most useful spectrum texture for defining arbitrary light colors.

![Gaussian_spectrum](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/a6543f27-9540-4034-a324-116c21e7edfc)

_Lamps emitting light around 589nm, with increasingly wide spectrum._

## Color Depth

Color depth, also known as color at depth, is a texture designed to make setting absorption simpler. Normally, you set absorption by defining the color that will be absorbed, resulting in a color control that is essentially "backwards". This texture allows you to instead set the desired result color and how far the light should penetrate before reaching that color.

Parameters
* Transmission color - The target color of the transmitted light as it reaches the defined depth.
* Depth - The depth at which the specified transmission color is reached.

## Regular Data

This generates a spectrum using numerical data as input. A frequency range should be provided plus a number of values for emissions at regular frequency intervals within that range.

## Irregular Data

This generates a spectrum using numerical data as input. A set of wavelengths and their respective emission power should be provided.

## Lampspectrum

Lampspectrum uses presets to load measured spectral data for various kinds of lamps.

![Overview_lampspectra_old_Version](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/d3684e2d-4f9c-4ba3-b0ff-859c9cd4a5d2)

_The whole set of Lampspectra._

## Examples

The color stripes are taken from the Gaussian wavelength (left to right): 380, 414, 448, 482, 516, 550, 584, 618, 652 and 686.

![Lampspectrum_01-01](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/533a55c2-0051-4a51-b1d6-7fe7d90faa0c)

_Natural Daylight._

![Lampspectrum_02-01](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/7c887716-09ae-4153-9e4e-4174e2b6450a)

_Paraffin Candle Flame._

![Lampspectrum_05-03](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/23d8725e-6acc-4c7f-a433-d50e00858ab9)

_SOX Low Pressure Sodium Discharge Lamp._

![Lampspectrum_07-01](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/654f9e73-2bb3-4d8e-a78d-077f106849fc)

_Regular High Brightness Blue LED._

![Lampspectrum_13-01](https://github.com/rrubberr/Flatpak-LuxRender/assets/11138056/ee46e6b1-ffdf-4c0a-96a2-698f9c376326)

_Sylvania [G8T5 8W] Germicidal Lamp._
