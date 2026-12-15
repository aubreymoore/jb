---
subject: Fourier shape descriptors 
# thumbnail: ./thumbnails/nice-image.png
date: 2026-12-14
authors:
  - name: Google AI
---
# Shape classification using Fourier descriptors

To build a shape classifier using Fourier descriptors, convert an object's closed boundary coordinates $(x_k, y_k)$ into a complex sequence $s(k) = x_k + j y_k$, apply a 1D Discrete Fourier Transform (DFT), normalize the resulting coefficients for translation, scale, and rotation, and feed them into a classifier (such as a Random Forest or SVM) or compare them via Euclidean distance. For an example workflow and dataset setup, see the Shape Recognition with Fourier Descriptors repository[^1][^2][^3][^4]. 

[^1]: (https://cis.temple.edu/~lakaemper/courses/cis595_2004/papers/fourierShape.pdf), 

[^2]: (https://www.math.ucdavis.edu/~saito/data/morphometrics/persoon-fu_fourier-descr-shape-discr.pdf), 

[^3]: (https://github.com/hidiryuzuguzel/shape-recognition-with-fourier-descriptors), 

[^4]: (https://www.youtube.com/watch?v=dhDFYIjQZYE&t=44)

1. Preprocess & Extract the Boundary

- Segment & threshold: Isolate the object silhouette as a clean binary mask and remove stray noise or small fragments.
- Trace the contour: Extract the ordered boundary pixels $(x_k, y_k)$ for $k = 0, 1, \dots, K-1$ around a closed loop.
- Resample if needed: Resampling contours to a fixed number of points K keeps frequency bins consistent across shapes of different perimeter lengths.[^5][^6][^7] 

[^5]: (https://ieeexplore.ieee.org/iel2/3469/10219/00479724.pdf), 

[^6]: (https://github.com/hidiryuzuguzel/shape-recognition-with-fourier-descriptors), 

[^7]: (https://www.youtube.com/watch?v=dhDFYIjQZYE&t=44)

2. Compute & Normalize Fourier Descriptors

- Complex boundary & DFT: Form $s(k) = x_k + j y_k$ and compute the 1D DFT coefficients A(u). Low-frequency terms capture the coarse outline, while higher-frequency terms capture corners and fine detail.[^8] 

[^8]: (https://www.youtube.com/watch?v=dhDFYIjQZYE&t=44)

- Translation invariance: Drop the u = 0 (DC) term, which encodes position/centroid offset.[^9][^10] 

[^9]: (https://cis.temple.edu/~lakaemper/courses/cis595_2004/papers/fourierShape.pdf), 

[^10]: (https://www.youtube.com/watch?v=dhDFYIjQZYE&t=44)

- Scale invariance: Divide remaining descriptor magnitudes by a reference magnitude (commonly $\vert{}A(1)\vert{}$ or the dominant fundamental mode) so size changes don't skew features.[^11][^12] 

[^11]: (https://cis.temple.edu/~lakaemper/courses/cis595_2004/papers/fourierShape.pdf), 

[^12]: (https://www.youtube.com/watch?v=dhDFYIjQZYE&t=44)

- Rotation & starting-point invariance: Taking magnitudes $\vert{}A(u)\vert{}$ removes phase shifts caused by rotation and starting-point changes around the boundary. (Keep complex phase information only if your classifier is trained on aligned orientations or if you need exact boundary reconstruction.)[^a][^b] 

[^a]: (https://cis.temple.edu/~lakaemper/courses/cis595_2004/papers/fourierShape.pdf), 

[^b]: (https://www.youtube.com/watch?v=dhDFYIjQZYE&t=44)

3. Build & Train the Classifier

- Select feature count: Truncate to the first P normalized coefficients (excluding u = 0) to form a compact feature vector—fewer coefficients run faster and resist boundary noise, while more coefficients help separate closely related shapes.[^c][^d][^e] 

[^c]: (https://www.academia.edu/99148156/Vehicular_shape_based_objects_classification_using_Fourier_descriptor_technique), 

[^d]: (https://www.youtube.com/watch?v=03sFpwKHR50), 

[^e]: (https://www.youtube.com/watch?v=dhDFYIjQZYE&t=44)

- Train or match: Use a standard tabular classifier (like Random Forest, SVM, or k-NN) on your feature vectors, or match query descriptors against class prototypes using Euclidean distance.[^f][^g] 

[^f]: (https://www.sciencedirect.com/science/article/abs/pii/S0143816606001990), 

[^g]: (https://www.math.ucdavis.edu/~saito/data/morphometrics/persoon-fu_fourier-descr-shape-discr.pdf)

For deeper mathematical background on boundary matching and invariance, you can also read Shape Discrimination Using Fourier Descriptors.[^h] 

[^h]: (https://www.math.ucdavis.edu/~saito/data/morphometrics/persoon-fu_fourier-descr-shape-discr.pdf)

If you want to tailor this into working code or a specific pipeline, let me know your:
- Input format (binary masks, polygon coordinates, or raw images)
- Target shapes & variation (clean geometric shapes, noisy outlines, or partially occluded/notched contours)
- Preferred stack (Python with NumPy/OpenCV/scikit-learn or another language)

# Are Fourier descriptors invariant to scale, rotation and translation? 

Yes—normalized Fourier shape descriptors can be made invariant to scale, translation, and rotation (as well as the starting point along a contour), though raw Fourier coefficients are not invariant on their own. Each transformation affects the frequency coefficients in a predictable way, so you normalize them depending on what you need.[^i][^j][^k] 

[^i]: (https://stackoverflow.com/questions/28067756/fourier-shape-descriptors), 

[^j]: (https://www.sciencedirect.com/topics/engineering/fourier-descriptor), 

[^k]: (https://www.materialsciencejournal.org/vol8no2/study-of-fourier-descriptors-and-its-laplace-transform-for-image-recognition/)

You can read a broader overview of these properties on the Fourier Descriptor Overview on ScienceDirect or see a practical normalization walkthrough in this Fourier Shape Descriptors Thread on Stack Overflow.[^l][^m] 

[^l]: (https://www.sciencedirect.com/topics/engineering/fourier-descriptor), 

[^m]: (https://stackoverflow.com/questions/28067756/fourier-shape-descriptors)

## How Each Invariance Works

- Translation: Moving a shape shifts its centroid. On a complex boundary representation $z(t) = x(t) + j y(t)$, translation only changes the DC (zero-frequency) component. Dropping the DC component—or subtracting the shape's centroid from contour points before taking the transform—removes translation sensitivity.[^n] 

[^n]: (https://stackoverflow.com/questions/28067756/fourier-shape-descriptors)

- Scale: Scaling a shape by a factor α scales the Fourier coefficients proportionally by α. You achieve scale invariance by dividing the descriptor magnitudes by a reference value, such as the magnitude of a chosen non-zero harmonic (like the first harmonic) or the maximum radius/magnitude.[^o][^p] 

[^o]: (https://demonstrations.wolfram.com/FourierDescriptors), 

[^p]: (https://stackoverflow.com/questions/28067756/fourier-shape-descriptors), [3] (https://www.youtube.com/watch?v=-54053DcSqg)

- Rotation (and starting point): Rotating a shape by an angle θ multiplies coefficients by a phase factor $e^{j\theta }$ (and shifting the starting point around the contour adds a linear phase shift across frequencies). Taking only the magnitudes (or carefully normalizing phase) makes the descriptor invariant to rotation and starting-point shifts.[^q][^r][^s][^t]

[^q]: (https://arxiv.org/pdf/1302.5894), 

[^r]: (https://stackoverflow.com/questions/28067756/fourier-shape-descriptors), 

[^s]: (https://www.youtube.com/watch?v=dhDFYIjQZYE), 

[^t]: (https://demonstrations.wolfram.com/FourierDescriptors)

## Practical Trade-Offs

- Loss of reconstruction when taking magnitudes: Dropping all phase information to get pure rotation invariance makes exact shape reconstruction impossible, since phase encodes relative orientation and contour ordering.
- High-frequency noise: High-order harmonics capture fine boundary detail and are sensitive to pixel/contour noise or discretization artifacts, so descriptors are often truncated to lower frequencies and smoothed. [^u]

[^u]: (https://www.sciencedirect.com/topics/engineering/fourier-descriptor)

If you share how you represent your shapes (2D boundary contours, binary masks, or polygon coordinates) and whether you need exact shape reconstruction, I can show you the exact normalization steps and code for your setup.

