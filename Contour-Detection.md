 - Call statistics, as well as unsupervised clustering, are calculated on
spectrotemporal contours.

 - Each USV’s contour is constructed by first calculating the frequency at maximum amplitude for each time point in the spectrogram, and then cleaned by removing non-tonal features such as silence or broad spectrum noise. The tonality of each audio signal is calculated by dividing the geometric mean of the power spectrum by the arithmetic mean and subtracting from 1. 

 - The tonality and amplitude thresholds may be changed in "Tools \> Change
Contour Threshold" or by adjusting the slider next to the tonality graph.

 - Higher values of tonality and amplitude will result in more conservative
contours.