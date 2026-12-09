# Instrumentation and Analysis Methods – Exercise Sheet 6

**Handout:** 9th Dec 2026 **Due:** 6th Jan 2027

## Geant4 exercises: silicon strip tracker

For the following exercises, we will try to reconstruct tracks using a silicon strip tracker simulated with Geant4. The tracker is in the folder [geant4](geant4/README.md) of your IAM26 fork: update your fork with *Sync fork* on its GitHub page (and run `git pull` if you work on a local clone) and use the Codespace or the local setup of [sheet 5](sheet_05.md). In the Codespace, open [**geant4/macros.ipynb**](geant4/macros.ipynb), restart the kernel, run the setup cell and then the tracker cell `run_macro('tracking2.C+')`.

In this exercise, we will use a tracker with three layers of silicon strips with a pitch of 150 µm and a thickness of 400 µm. Overall, 8000 strips (channels) are simulated, so the processing of the geometry might take some time. When you start generating events, you will notice that the charged particles are bent by a magnetic field. The ultimate aim of the exercises will be to measure the momentum of the particle with this tracker.

<p align="center"><img src="figures/tracker.png" width="60%" alt="Tracker with three silicon layers and a curved muon track"></p>

Please upload your solutions (text/plots) to Moodle. Do not forget to write the names of all team members on the solution.

## Exercise 1: Getting familiar with the setup (2 points)

Run the example in **macros.ipynb** with

``` python
run_macro('tracking2.C+')
```

or locally in a terminal with

``` bash
root -l run_g4.C tracking2.C+
```

This also loads the geometry, so you have to restart the kernel (quit and restart ROOT) after every change to the file.

When you run the macro **tracking2.C**, muons with a momentum of 1.0 GeV are shot into the tracker. In the end, you will see histograms showing the signal for every strip of the three layers. (In the ROOT GUI you can zoom into a histogram with a pressed left mouse button over the $x$-axis.) To simulate the strip signals, the energy deposited in a strip has been translated into a number of counts ranging from 0 to 255 that is proportional to the deposited energy and contains the contribution of some noise from the "read-out".

You can zoom to one of the silicon layers in the event display with the mouse wheel (in the ROOT GUI: right-click, select `ZoomMove` and mark a rectangular area). After doing this a few times, you can see the individual strips that the particle traversed. This allows you to relate the signal in the strips to the trajectory of the muon.

a) (1 point) Study the width of the cluster (set of adjacent strips with signal). What is the average width of the cluster for the third layer (histogram `hlayer3`)? Look also at the other two layers (histograms `hlayer1` and `hlayer2`). Why are these clusters narrower?

b) (1 point) Change the momentum of the muon at line 401 of **tracking2.C**. How do the trajectory and the width of the cluster for the third layer change?

## Exercise 2: Hit reconstruction in a strip tracker (6 points)

We have to estimate the position of the particle in the detector from the cluster. These position estimates (hits) can then be used to determine the trajectory. Run the macro for 400 events by changing `nevt` at line 400 and look at the histogram `hresid2`. It is filled in the function `plotResiduals` and shows the difference (the residual) between the reconstructed hit position $z_\text{hit}$ and the position at which the particle crossed the center of the second layer $z_\text{true}$. The current reconstruction algorithm estimates the position using the center of the strip with the highest signal in a cluster.

a) (1 point) Is this algorithm sufficient?

b) (1 point) Rerun the macro and study the residuals and clusters. Add a noise cut at line 145 to reduce the number of fake hits. Motivate your choice of the cut value.

c) (2 points) The `reconstructHitsBinary` function at line 231 sets the estimated $z$ position of the hit based on the location of the strip with the highest signal in the cluster. The cluster contains:

   - `ZofFirstStrip`: the $z$ position (center) in cm of the first (lowest) strip in the cluster
   - `pitch`: the pitch in cm
   - `nStrips`: the number of adjacent strips with counts
   - `signal(istrip)`: the signal of the $i$th strip inside the cluster (the $i$th strip is $i$ times the pitch away from the first strip)

   Implement the function `reconstructHitsWeighted` that uses the weighted mean of the center positions of all strips that belong to a cluster. Change the `reconstructHits` function at line 265 to call your new function. How does the resolution (standard deviation of the residuals) change for the three layers?

d) (2 points) Now also derive and compute the estimated uncertainty on the $z$ position $\sigma_z$ and set it with `setErrZ`. Compare it to the simulation: fill additional histograms showing the pull distribution $\frac{z_\text{hit}-z_\text{true}}{\sigma_z}$ (residual divided by its uncertainty) to validate your error estimate. (Create the histograms at line 28, fill them in the `plotResiduals` function and draw them at the end of `tracking2`.)
