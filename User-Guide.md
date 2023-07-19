# Summary
...

# Details
## Operation
### Processing (img)
- Process (img)
- Quit (img)
- Task indicator (img)
### Save calibration file
- Save control
- Confirmation

## Control tabs (img, red box around tabs)
### File
- Import
See Program Documentation for required file format. 
  - Spectra folder
  - Voltage file
- Export
  - Calibration folder
  - Filename
### Pixel
- Calibration

Pixel-wavelength calibration information. Input the two sampled pixel numbers and corresponding wavelengths.
- SLM Info

Number of pixels in the SLM.
### Bounds
- Voltage

Min and max voltages. Used to restrict the voltage range which is calibrated. Ensure that the transmission curve within the voltage range is as expected. If the specified range is greater than the range in the collected data, the program will use as much data as is available.
This setting is usually only necessary when the starting voltage in the collected data falls below 450 counts.
- Wavelength

Min and max wavelength. Used to specify endpoints of the wavelength range to calibrate. Choose values so that most voltage-transmission curves in the wavelength range (as indicated in the Info Bar) have enough signal-to-noise ratio to retrieve phase without errors. It isn't necessary for the wavelength values to match the wavelengths actually sampled, the nearest sampled wavelength will be chosen automatically. 
Wavelengths outside the specified range are not processed for phase calibration. Instead, the phase-voltage calibration from the nearest endpoint will be used as a good approximation. Ensure especially that the phase calibration at the endpoints of the wavelength range are as expected. 

### Processing

## Info Bar

## Graph panels
### Voltage-transmission
### Extracted data

