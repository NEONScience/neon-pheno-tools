GLCM (Gray-Level Co-occurrence Matrix) Features:

  Contrast - Measures local intensity variation.
  Higher values indicate more variation between
  neighboring pixels. Values range from 0 (uniform)
   to high numbers (high contrast).

  Dissimilarity - Similar to contrast but with
  linear weighting. Measures how different
  neighboring pixel pairs are. Values range from 0
  (identical neighbors) to higher values (very
  different neighbors).

  Homogeneity - Measures local uniformity. Higher
  values indicate more uniform texture. Values
  range from 0 to 1, where 1 is perfectly
  homogeneous.

  Energy - Measures textural uniformity and
  orderliness. Higher values indicate more
  uniform/repetitive patterns. Values range from 0
  to 1.

  Correlation - Measures linear dependency between
  pixel pairs. Values range from -1 to 1,
  indicating how correlated neighboring pixels are.

  Additional Texture Features:

  LBP Variance - Local Binary Pattern variance
  measures texture roughness. Higher variance
  indicates more complex/varied local patterns.

  Mean Intensity - Average pixel brightness in the
  region (0-255 scale).

  Std Intensity - Standard deviation of pixel
  intensities, measuring brightness variation
  within the region.

  Area - Number of pixels in the region.

  These metrics help distinguish between different
  surface types (snow vs. non-snow) and texture
  patterns in the phenocam images for automated
  snow depth measurement.