---
layout: project
title: Design and Wind-Tunnel Evaluation of a Fixed-Speed Small Wind Turbine Rotor
description: Designing printable turbine blades, checking structural strength, and comparing wind-tunnel performance with aerodynamic predictions.
technologies: [CAD, Structural Analysis, Additive Manufacturing, Wind-Tunnel Testing, Data Analysis]
image: /assets/images/airfoil.png
---

<div class="turbine-project" markdown="1">

## Project overview

Our team was asked to design and test a three-blade wind turbine rotor in the Big Blue wind tunnel. Our goal was to maximize shaft power at a fixed 1,250 RPM, averaged over a prescribed range of wind conditions. This represents a small turbine that must perform across changing winds without varying its operating speed.

The challenge was to balance aerodynamic performance with manufacturing and mechanical constraints: blades no longer than 6 inches, less than 2 inches of axial depth, sufficient joint strength, and compatibility with the test rig’s brake and speed limits.

**Team:** Matthew Heering, Max Kinder, Matt Pianka, and Garrett Smith · **Course:** MAE 4272

## My contribution

I created the blade CAD, performed the structural analysis, and contributed to both the formulation of the procedure and the analysis of the test results. My work connected the aerodynamic blade geometry to a printable part, checked the blade-root connection under loading, and helped interpret the gap between predicted and measured performance.

## Design process

Our team selected a NACA 6409 airfoil and used a blade-element momentum model—an aerodynamic model that evaluates sections along the blade—to predict power. The blade’s width and twist varied along its span to suit the changing local airflow.

The CAD evolved through three versions. We first established the blade geometry, then thickened the trailing edge to 0.028 inches for printing and offset the root to increase joint contact area. A final 0.040-inch root fillet reduced the sharp corner at the most highly stressed part of the connection. The finished geometry measured 5.982 inches long and 1.343 inches deep, within the dimensional limits.

For the structural check, I evaluated the combined effects of aerodynamic loading and centrifugal force at the blade root. The team’s worst-case calculation at 10 m/s and 2,000 RPM gave a nominal stress of about 18 MPa, compared with the material’s 55 MPa flexural strength. Accounting for stress concentration supported a more conservative 1,750 RPM working limit.

<figure>
  <a href="{{ '/assets/projects/wind-turbine/blade-cad.png' | relative_url }}"><img src="{{ '/assets/projects/wind-turbine/blade-cad.png' | relative_url }}" alt="Dimensioned blade CAD views showing a 5.982-inch blade length and 1.343-inch axial depth." loading="lazy"></a>
  <figcaption>Blade CAD checks for length and axial clearance. The root geometry also had to fit the common hub and support the blade loads.</figcaption>
</figure>

## Testing summary

The rotor was tested over two wind-tunnel sessions. At each wind speed, the team gradually increased magnetic-brake current from free spin until the rotor stalled. Current was increased in one direction because the brake’s calibration depended on its loading history.

We analyzed wind speed, rotor RPM, and brake torque inferred from current. Three records at each step were averaged to calculate shaft power and the power coefficient—the fraction of available wind power captured by the rotor. We then interpolated power at 1,250 RPM and weighted the results by the assigned wind distribution to compare the hardware with the model.

## Results and engineering lessons

At the 5.21 m/s design point, the rotor delivered 0.85 W, compared with the model’s 2.2 W prediction. Estimated wind-weighted power was 0.54–0.66 W, below the 1.49 W target. That range reflects incomplete coverage and changes in the test setup between sessions, rather than a statistical confidence interval.

<figure>
  <a href="{{ '/assets/projects/wind-turbine/power-coefficient.png' | relative_url }}"><img src="{{ '/assets/projects/wind-turbine/power-coefficient.png' | relative_url }}" alt="Measured power coefficient versus tip speed ratio at five wind speeds, with predicted performance above the measured curves." loading="lazy"></a>
  <figcaption>Measured aerodynamic efficiency increased with wind speed but remained below the model predictions. Tip speed ratio compares blade-tip speed with incoming wind speed.</figcaption>
</figure>

<figure>
  <a href="{{ '/assets/projects/wind-turbine/shaft-power.png' | relative_url }}"><img src="{{ '/assets/projects/wind-turbine/shaft-power.png' | relative_url }}" alt="Shaft power at 1,250 RPM versus wind speed, comparing two test sessions and the predicted 2.2-watt design point." loading="lazy"></a>
  <figcaption>Measured shaft power at the fixed operating speed. The dashed curve is extrapolated above 5.5 m/s; the second session produced lower output after changes to the rig.</figcaption>
</figure>

The blades remained intact and the rotor stayed within the dimensional, brake-torque, and hard speed limits. It did exceed our more conservative working speed during free spin, reaching 1,983 RPM against a 2,000 RPM hard limit.

Our analysis identified reduced lift at the blade’s small scale as the most likely reason for the power shortfall. The actual airflow conditions were below the Reynolds-number range initially assumed in the design. Changes in hub fit and a slightly bent shaft also limited comparisons between test days, and the brake calibration was not independently verified, so the aerodynamic explanation remains a diagnosis rather than a proven cause.

The next iteration would use airfoil data matched to the actual operating conditions, evaluate a lower operating speed, and repeat testing with a consistent hub, shaft, and verified brake calibration. The project reinforced the importance of connecting aerodynamic assumptions, manufacturable geometry, structural checks, and controlled testing.

## Final report

[Open or download the final report (PDF)]({{ '/assets/pdfs/4272_final_report.docx.pdf' | relative_url }})

<iframe
  src="{{ '/assets/pdfs/4272_final_report.docx.pdf' | relative_url }}"
  title="Design and Wind-Tunnel Evaluation of a Fixed-Speed Small Wind Turbine Rotor — final report"
  width="100%"
  height="900"
  style="border: 0; height: 80vh; min-height: 500px;">
</iframe>

</div>
