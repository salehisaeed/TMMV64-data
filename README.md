# TMMV64 data

Data files for the homework of **TMMV64 Machine Learning for Mechanical Engineering**, Linköping University.
The course notebooks download them from here. Each file below names its source; please cite the source, not this
repository, when you use the data.

## hw1: cylinder wake at Re = 1000

| File | Size |
|:--|--:|
| `hw1/cylinder_Re1000_fine_velocity.npz` | 83 MB |
| `hw1/cylinder_Re1000_fine_vorticity.npz` | 45 MB |

A two-dimensional simulation of the flow past a circular cylinder at Reynolds number 1000 (OpenFOAM, diameter 1,
inflow speed 1): 201 snapshots from t = 70 to 120 with a step of 0.25, on the 58 582 mesh cells with x ≤ 14
diameters. The velocity components u, v are in one file, the vorticity in the other; the values are the cell values
of the simulation, with the cell centers, areas and a triangulation for plotting. Being two-dimensional, this is a
periodic laminar wake.

Source: Saeed Salehi, Linköping University (simulation made for this course). License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## hw2: wind turbine and bearing vibration

| File | Size |
|:--|--:|
| `hw2/kelmarsh_t1_2016-2017.npz` | 1.3 MB |
| `hw2/kelmarsh_t1_2016-2017.csv` | 5.7 MB |
| `hw2/bearing_cwru_12k.npz` | 6.0 MB |

**`kelmarsh_t1_2016-2017.npz`** (used by the notebook): the records of the CSV file below that have a wind speed and a
power, as NumPy arrays (year, month, wind, power, pitch, rotor_speed, t_ambient, wind_direction), with a status for
each record: `clean` (running normally), `curtailed` (running, but the power limited by the grid operator), `warning`,
`stop` or `low wind`. Same source and license as the CSV file.

**`kelmarsh_t1_2016-2017.csv`**: ten-minute records of turbine 1 of the Kelmarsh wind farm (England) for 2016 and
2017: wind speed, power, pitch angle, rotor speed, ambient temperature, wind direction and the logged state of the
turbine. A reduced copy (one turbine, two years, eight columns) of the original data.

Source: Plumley, C. and Takeuchi, R., *Kelmarsh wind farm data*, Zenodo, version 4 (2025),
[doi:10.5281/zenodo.16807551](https://doi.org/10.5281/zenodo.16807551). License: CC BY 4.0. Changes: the records of
one turbine and two years were selected and the columns renamed.

**`bearing_cwru_12k.npz`**: vibration of a motor bearing (drive-end bearing SKF 6205, accelerometer at the drive end,
12 kHz), healthy and with seeded faults of three kinds (inner race, ball, outer race at 6 o'clock), fault diameters
0.007, 0.014 and 0.021 inch, motor loads 0 to 3 hp: 40 recordings, the first 5 s of each. The healthy recordings,
made at 48 kHz, were decimated to 12 kHz.

Source: Case Western Reserve University Bearing Data Center,
[engineering.case.edu/bearingdatacenter](https://engineering.case.edu/bearingdatacenter). A reduced copy of their
data, shared here for teaching with credit to the Bearing Data Center. For the original data and more information,
see their website. It will be removed on request.

## hw3: airfoil self-noise and steel plate faults

| File | Size |
|:--|--:|
| `hw3/airfoil_self_noise.npz` | 9 kB |
| `hw3/steel_plates_faults.npz` | 131 kB |

**`airfoil_self_noise.npz`**: the noise of NACA 0012 blade sections in the anechoic wind tunnel of NASA Langley,
1503 one-third-octave bands of 106 measured spectra. Arrays: frequency (Hz), angle (angle of attack, degrees), chord
(m), speed (flow speed, m/s), thickness (suction-side displacement thickness at the trailing edge, m), noise (scaled
sound pressure level, dB), and spectrum (the number of the measured spectrum, 0 to 105, one per chord, speed and
angle, added here).

Source: T. F. Brooks, D. S. Pope and M. A. Marcolini, *Airfoil self-noise and prediction*, NASA Reference
Publication 1218 (1989). Data: Brooks, T., Pope, D. and Marcolini, M., *Airfoil Self-Noise*, UCI Machine Learning
Repository (1989), [doi:10.24432/C5VW2C](https://doi.org/10.24432/C5VW2C). License: CC BY 4.0. Changes: the columns
stored as named arrays; the spectrum number added.

**`steel_plates_faults.npz`**: 1941 surface faults of steel plates, each described by 27 measured numbers (features,
with their names in names) and its kind (kind, one of the seven in kinds: pastry, Z scratch, K scratch, stains,
dirtiness, bumps, other).

Source: Buscema, M., Terzi, S. and Tastle, W., *Steel Plates Faults*, UCI Machine Learning Repository (2010),
[doi:10.24432/C5J88N](https://doi.org/10.24432/C5J88N); Semeion Research Center of Sciences of Communication, Rome.
License: CC BY 4.0. Changes: the seven indicator columns of the kind stored as one array of names.

## hw4: wakes behind five bluff bodies

| File | Size |
|:--|--:|
| `hw4/wake_circle.npz` | 34 MB |
| `hw4/wake_square.npz` | 34 MB |
| `hw4/wake_triangle.npz` | 34 MB |
| `hw4/wake_ellipse.npz` | 33 MB |
| `hw4/wake_plate.npz` | 34 MB |

Two-dimensional laminar simulations (OpenFOAM) of the flow around five bodies of the same frontal height D = 1 in a
uniform flow of speed 1: a circle, a square, an equilateral triangle with its apex upstream, a 2:1 ellipse along the
flow and a flat plate across the flow, each at nine Reynolds numbers, Re = 60 to 250. Each file holds one body: the
vorticity (omega, float16) of 101 snapshots from t = 100 to 150 (step 0.5) on a uniform 81 x 241 grid
(x = -2 to 22, y = -4 to 4, spacing 0.1 D; zero inside the body, marked by mask), and per Reynolds number the
Strouhal number (St), the mean drag coefficient (Cd) and the rms lift coefficient (Cl_rms).

Source: Aditya Prakash Ghosh, Linköping University (simulations made for this course). License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## plate-holes: strain around five holes in a loaded plate

| File | Size |
|:--|--:|
| `plate-holes/plate_circle.npz` | 23 MB |
| `plate-holes/plate_square.npz` | 23 MB |
| `plate-holes/plate_triangle.npz` | 23 MB |
| `plate-holes/plate_ellipse.npz` | 23 MB |
| `plate-holes/plate_slot.npz` | 23 MB |

Linear elastic finite-element solutions (plane stress, Poisson's ratio 0.3, quadratic triangles) of a large plate
(radius 150 D) with one hole of height D = 1 at its center: a circle, a square, an equilateral triangle with a corner
pointing towards -x, a 2:1 ellipse along x and a narrow slot (0.1 D x D) across x. The plate is loaded far from the
hole by principal stresses 1 and lam at the angle theta to the x axis: nine biaxial ratios lam = -1 to 1 (step 0.25)
and 100 directions theta = 0 to 178.2 degrees (step 1.8). Each file holds one hole: the shear strain the hole adds
(gamma, float16, in units of sigma_1 / E; the shear strain of the plate minus that of the same load without the hole)
on a uniform 81 x 181 grid (x = -2 to 16, y = -4 to 4, spacing 0.1 D; zero inside the hole), with random measurement
noise of standard deviation 0.02 added (noise).

Source: Saeed Salehi, Linköping University (computed for this course). License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## projects/turbofan: turbofan engine degradation (NASA C-MAPSS)

| File | Size |
|:--|--:|
| `projects/turbofan/CMAPSSData.zip` | 12 MB |

**`CMAPSSData.zip`**: simulated run-to-failure data of a fleet of turbofan engines, four subsets (FD001 to FD004: one
or six operating conditions, one or two fault modes). For each subset, `train_FD00k.txt` (engines run until failure),
`test_FD00k.txt` (engines stopped some time before failure) and `RUL_FD00k.txt` (the true remaining life of each test
engine); text files with 26 columns (engine, cycle, three operational settings, 21 sensors). NASA's `readme.txt` is
included.

Source: A. Saxena and K. Goebel, *Turbofan Engine Degradation Simulation Data Set*, NASA Prognostics Data Repository,
NASA Ames Research Center (2008),
[nasa.gov/.../pcoe-data-set-repository](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/).
The data are described in A. Saxena, K. Goebel, D. Simon and N. Eklund, *Damage propagation modeling for aircraft
engine run-to-failure simulation*, PHM08, Denver (2008). NASA states no license; it asks users to acknowledge the
repository and the donors of the data. A copy of NASA's data files (without the paper that NASA's zip file also
holds), kept here so that the course does not depend on the original address. It will be removed on request.

## projects/woven: elastic properties of unidirectional and woven composites

| File | Size |
|:--|--:|
| `projects/woven/ElasEngCoefDataSet.xlsx` | 0.3 MB |

**`ElasEngCoefDataSet.xlsx`**: finite element results of representative volume elements of composites. The sheet
`400DataPoints` holds 400 Sobol samples of five inputs (matrix modulus and Poisson's ratio, fiber modulus and
Poisson's ratio, fiber volume fraction `phiF`; moduli in MPa) and, for each, the engineering constants of a 3D
unidirectional RVE with random fibers (1 = fiber direction) and four properties of a plain-weave ply (Ex, Ey, Gxy in
GPa, and νxy). Reading it with pandas needs `openpyxl`.

Source: E. Ghane, M. Fagerström and S. M. Mirkhalaf, *A multiscale deep learning model for elastic properties of
woven composites*, International Journal of Solids and Structures 282 (2023) 112452,
[doi:10.1016/j.ijsolstr.2023.112452](https://doi.org/10.1016/j.ijsolstr.2023.112452). The authors' file, unchanged,
from their repository [github.com/EsanGhaneh/MultiscaleElasticWovenNeuralNet](https://github.com/EsanGhaneh/MultiscaleElasticWovenNeuralNet).
License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); please cite the paper.

## projects/laminate: classical laminate theory

| File | Size |
|:--|--:|
| `projects/laminate/clt.py` | 2 kB |

**`clt.py`**: classical laminate theory in Python (NumPy): the reduced stiffness of a ply, its rotation, and the ABD
matrix of a laminate with its inverse. Code, not data: download it next to your notebook and `import clt`.

Source: Ehsan Ghane, written for this course (TMMV64, Linköping University).

## convolutional-networks: the code behind the slides on convolutional neural networks

| File | Size |
|:--|--:|
| `convolutional-networks/concrete_cracks_64.npz` | 9 MB |
| `convolutional-networks/mnist.npz` | 11 MB |
| `convolutional-networks/liu_logo_38x22.png` | 1 kB |
| `convolutional-networks/concrete_wall.jpg` | 0.3 MB |
| `convolutional-networks/middelgrunden_480x300.png` | 53 kB |
| `convolutional-networks/cylinder_wake_sensors.npz` | 28 MB |

**`concrete_cracks_64.npz`**: 3000 squares of concrete photos, half with a crack, half without, as 64 × 64 gray images
(`images`, uint8) with the label `crack` (1 or 0). Drawn at random from the 40 000 squares of the original data set,
shrunk from 227 × 227 color.
Source: Ç. F. Özgenel, Concrete Crack Images for Classification, Mendeley Data (2019),
[doi:10.17632/5y9wdsg2zt.2](https://doi.org/10.17632/5y9wdsg2zt.2). License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

**`cylinder_wake_sensors.npz`**: the cylinder wake ready for learning the whole field from 12 × 6 sensors. For three
sets of moments, the sensor readings `sensors_<set>` (moments × 2 × 6 × 12: u, v) and the whole fields `fields_<set>`
(moments × 2 × 97 × 193, float16): `train`, Re = 100 and 1000, t = 300.2 to 314.9, with their mirror images
(y → −y, v → −v); `check`, t = 315 to 317, likewise; `Re500`, Re = 500, t = 300.2 to 325, for testing. Also the grid `x`,
`y`, the `cylinder` mask and the sensor positions `sensor_x`, `sensor_y`, on a uniform grid of spacing D/16 (`x` from
−1 to 11 D, `y` from −3 to 3 D). Source: Saeed Salehi, Linköping University (simulations made for this course,
OpenFOAM). License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

**`middelgrunden_480x300.png`**: the Middelgrunden offshore wind farm near Copenhagen, a row of turbines and their
reflections, in gray, cropped and shrunk to 480 × 300 pixels. Source: photo by Kim Hansen, postprocessing by Richard Bartz and Kim Hansen, Wikimedia Commons,
[File:Middelgrunden wind farm 2009-07-01 edit filtered.jpg](https://commons.wikimedia.org/wiki/File:Middelgrunden_wind_farm_2009-07-01_edit_filtered.jpg).
License: [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).

**`mnist.npz`**: the MNIST handwritten digits, 60 000 to train on and 10 000 to test on, 28 × 28 gray pixels (`x_train`,
`y_train`, `x_test`, `y_test`, uint8). Source: Y. LeCun, C. Cortes and C. J. C. Burges, *The MNIST database of handwritten
digits* (1998). License: [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).

**`liu_logo_38x22.png`**: the logo of Linköping University drawn in 38 × 22 black or white pixels, for the pixel examples
of the lecture. © Linköping University; for teaching in this course.

**`concrete_wall.jpg`**: one photo of a cracked concrete wall (1137 × 853). Source: Ç. F. Özgenel, Mendeley Data,
[doi:10.17632/jwsn7tfbrp.1](https://doi.org/10.17632/jwsn7tfbrp.1). License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## physics-informed: the code behind the slides on physics-informed machine learning

| File | Size |
|:--|--:|
| `physics-informed/cylinder_wake_camera.npz` | 0.5 MB |

**`cylinder_wake_camera.npz`**: the cylinder wake at Re = 100 as a PIV camera would see it, for training a
physics-informed network that finds the velocity where nothing was measured and the pressure. The velocity `u`, `v`
(60 moments × 357 points) at the moments `t` (300.2 to 312, two shedding periods) on a grid of spacing 0.25 D (`x`,
`y`), with nothing inside the cylinder (diameter 1, at the origin) and nothing in the laser shadow behind it
(x > 0, |y| < 0.6). For checking only, the simulation's answer at one moment `t_check` on its 21 626 mesh cells in the
window x from −1 to 8, y from −2 to 2: `x_check`, `y_check`, `u_check`, `v_check` and the pressure `p_check` (its mean
removed). Source: Saeed Salehi, Linköping University (simulation made for this course, OpenFOAM). License:
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
