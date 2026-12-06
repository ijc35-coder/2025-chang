---
layout: project
title: Wind Turbine Blade Design
description: The Effect of Airfoil Camber on Power Generation
technologies: [CAD, MATLAB, Thin airfoil theory, Structural analysis, Experimental design]
image: /assets/images/bladeprint.png
---

# The Effect of Airfoil Camber on Power Generation

In our senior Mechanical Engineering Fluids and Heat Transfer Laboratory, we were tasked with designing and testing blades for a small-scale wind turbine. Our group chose to investigate how increasing airfoil camber affects aerodynamic performance and shaft power generation. Using a blade from a previous laboratory experiment as our baseline (named Blade #7), we modified its NACA 4412 airfoil to a NACA 8412, doubling the maximum camber from 4% to 8% while keeping all other aspects of the original blade geometry constant. Our objective was to determine whether increased camber could improve wind turbine power generation. 

<!-- Blade Close-up -->
<figure class="inline-image-l">
  <img src="{{ '/assets/images/bladehand.png' | relative_url }}" alt="BladeinHand">
  <figcaption>Blade Close-up</figcaption>
</figure>

<!-- Blade during testing -->
<figure class="inline-image-l">
  <img src="{{ '/assets/images/blade.png' | relative_url }}" alt="BladeTurbineTesting">
  <figcaption>Blade During Testing</figcaption>
</figure>

We hypothesized that an increased camber would generate greater lift at lower angles of attack, allowing the blade to maintain higher torque to produce greater shaft power at higher rotational speeds. To ensure our blade could withstand the expected aerodynamic loads during testing, we also evaluated the structural feasibility of the design. Using a MATLAB model we developed which incorporated thin airfoil theory, we calculated a theoretical maximum stress of 0.716 MPa, significantly below the 55 MPa flexural strength of our 3D-printing material, Accura 25.

We tested our modified blade in a wind tunnel at a wind speed of approximately 3.5, 5, and 6.5 m/s, measuring shaft power across a range of rotational speeds. At a wind speed of approximately 5 m/s, we were able to compare our results with the baseline NACA 4412 power curve from our previous laboratory experiment. The modified blade generated greater measured shaft power across the overlapping rotational-speed range, with the greatest differences occurring at higher RPM. By generating power curves we showed that these results were consistent with our hypothesis that increased camber could improve higher-RPM performance. Testing at additional wind speeds also demonstrated how shaft power increased with wind speed, although equivalent baseline data with the NACA 4412 blade were unavailable for direct comparisons at those conditions.

<!-- PowerCurve -->
<figure class="inline-image-l">
  <img src="{{ '/assets/images/bladegraph.png' | relative_url }}" alt="PowerCurve">
  <figcaption>Power curve comparison of NACA 4412 (Blade 7) and NACA 8412 (New Design) blades at approximately 5 m/s.</figcaption>
</figure>

My contribution to this design project was focused on analyzing the experimental data and developing MATLAB visualizations to compare the modified NACA 8412 blade against the baseline NACA 4412 blade design. Through these visualizations we could easily evaluate our hypothesis and see how camber affects blade performance. I also helped to develop the MATLAB script which calculated the blade’s theoretical maximum stress under aerodynamic loading to ensure our blade would remain within the material’s allowable stress limits throughout testing.
 
