This composite is a variation on JMA's True Color Reproduction for the AHI instrument (Himawari 8 & 9)

It appears that JMA utilize the following for their imagery: 

* Both an uncorrected and atmospherically corrected composite for blending at large solar zenith angles
* Separate solar zenith cutoffs
* Linear contrast stretch for brightness adjustment

This composite uses:

* Only one atmospherically corrected composite
* Custom crude stretch to improve processing time 
* Atmospheric correction with `aerosol_type: rayleigh_only`

It's suggested that a night band be used to blend out the imagery at large solar zenith angles.

[JMA TCR Reference](http://www.jma.go.jp/jma/jma-eng/satellite/introduction/TCR.html)

# Sample imagery

![](https://user-images.githubusercontent.com/57386258/132075928-4dac75f2-a80e-420c-99ee-28bcc5c51348.jpg)

![](https://user-images.githubusercontent.com/57386258/132075933-9b92f19d-dafe-4182-b3ae-981ce6e95c56.jpg)

![](https://user-images.githubusercontent.com/57386258/132075917-a947d19c-5432-4fd1-9e72-30db35747f2e.jpg)



