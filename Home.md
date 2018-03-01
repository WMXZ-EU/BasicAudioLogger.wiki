# Welcome to the _BasicAudioLogger_ wiki!


The _BasicAudioLogger_ is, as indicated by the name a basic framework for logging audio to uSD on Teensy 3.6 (It could be used also on a Teensy 3.5 possible but has not been tested)

## The _BasicAudioLogger_ supports 
different audio interfaces that are build in into the Teensy  
- ADC, ADC_Stereo
- I2S, I2S_32, I2S_QUAD 

The I2S_32 mode is a special interface for an improved acquisition of 24 bit MEMS microphones. All other interfaces are based on the standard PJRC Audio library

## The _BasicAudioLogger_ implements
- variable sampling frequency
- scheduled acquisition
- audio-triggered archiving
- single file / event archiving

## The _BasicAudioLogger_ uses
* Audio library from PJRC
* SdFs from Bill Greiman, which needs to be downloaded
* modified queue object from the Audio library
* modified I2S input object from the Audio library for 24 bit I2S acquisition 

The sampling frequency of all supported devices can be modified. The modification is carried out during setup.

