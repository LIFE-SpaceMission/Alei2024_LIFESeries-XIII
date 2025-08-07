# Large Interferometer For Exoplanets (LIFE): XIII. The Value of Combining Thermal Emission and Reflected Light for the Characterization of Earth Twins

  
Noisy spectra for LIFE and LUVOIR-B of a cloudfree Earth used as input for the retrievals in LIFE XIII  (Alei et al. 2024; A&A, 689, A245). 

Link to paper: 	https://doi.org/10.1051/0004-6361/202450320

All spectra assume the Earth to orbit a G2V star (Sun-like) on a circular 1AU orbit  at a distance of 10pc from the observer.  
  
  
## Description of the subdirectories:  
  
  
- `simplified_noise/`  
   Containes two subfolders, one for LIFE and one for LUVOIR-B. This is the simplified noise simulation, which assumes a reference wavelength and then assumes that errorbar for the whole spectrum (e.g., Figure 3)
  
- `lifesim_psg_noise/`  
   Containes two subfolders, one for LIFE and one for LUVOIR-B. This is the high-fidelity noise simulation, where the noise has been calculated with LIFEsim and PSG for 1 hr exposure time, then one or multiple reference wavelength points are assumed to have SNR=10 and the full errorbar is scaled accordingly (see text for details, e.g., Figure 8)

  
  
## Structure of the files:  
  
Each file contains the following 3 columns:  
  
  
``` 
	First Column      Second Column         Third Column           
	Wavelengths      Flux at 10 pc       Noise on Flux at 10 pc  
	[micron]       [erg s-1 Hz-1 m-2]     [erg s-1 Hz-1 m-2]
      
```