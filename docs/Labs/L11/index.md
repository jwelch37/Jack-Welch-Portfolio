# L11 – SLA Snap Fit

## Research

For my design, I am making a cord organizer. Two parts with two holes will snap fit together where a small cord like a phone charger can be kept looped and not get tangled in my bag. I am going to use a cantilever snap fit to connect the two pieces.  

It is recommended for optimal arm design of cantilever snap fits to use a 30% decrease in thickness from root to free end to reduce strain on the arms. This way the cross section relates more proportionally to the varying load. It is also good practice to include fillets at the root of the arms, with a radius of a factor 0.6 to the arm thickness, as can be seen on fig.9 of the Snap-fit joints for Plastics document. Deflection and strain are the main mechanical properties that govern performance, where strain and length are inversely related to the height of the arm to calculate permissible deflection as seen on the design type-cross section table.  

**Resources:**  
https://instructure.charlotte.edu/courses/272053/pages/week-11-sla-designing-interlocking-parts?module_item_id=7944823  
https://www.hubs.com/knowledge-base/how-design-parts-sla-3d-printing/  


## Design

 I am going to use cantilever snap fits, using a diminishing cross section on the arms of 30% from root to the free end to reduce strain on the arms that connect the two pieces of the cord organizer. 

I made a sketch defining all the dimensions before doing my CAD. 

<img src="sketch.jpg" width="50%" alt="Description">  

I used researched recommendations on the taper from the Snap-fit joints for Plastics and certain dimensioning recommendations from the "How to Design for SLA 3D Printing" resource for wall thickness for hollow parts and its recommendation of drainage holes for hollow parts.  

I made the thickness of the arms a permissible thickness for bending without breaking and used a arm and triangular hook interface. The arms are connected parallel to the inside of the top of piece, this gives great support similar to how a fillet on a root would. The clearance between the triangular hook and arm's hole is 0.01in, this allows an ease of assembly while not allowing much wiggling between the two parts.  

**CAD Process:**  

<img src="CAD1.png" width="50%" alt="Description">  
<img src="CAD2.png" width="50%" alt="Description">  
<img src="CAD3_holes.png" width="50%" alt="Description">  
<img src="CAD_cliptriangle.png" width="50%" alt="Description">  
<img src="CAD4.png" width="50%" alt="Description">  
<img src="CAD5_drainage.png" width="50%" alt="Description">  
<img src="CAD5.5_extensions.png" width="50%" alt="Description">  
<img src="CAD6_extensions.png" width="50%" alt="Description">  
<img src="CAD7_snapholes.png" width="50%" alt="Description">  
<img src="CAD8.png" width="50%" alt="Description">  
<img src="CAD_assembly.png" width="50%" alt="Description">  

At some points I edited dimensions that I thought would be feasible but after modeling did not function or look as I intended.  


## Preprocessing and Printing  

For the print, I printed with Saniyah Wilson on the same bed with grey resin. The grey resin is better for the snap fit function because it has more ductile properties. I oriented my parts at a 30 degree angle as recommended by the printing for SLA resource. I used a 0.10mm layer height, ideally I would've used a 0.050mm height since my print had small and precise components but I was short on time and that would have doubled the printing time.  

<img src="print_angle.png" width="50%" alt="Description">  
<img src="L11printbed.png" width="50%" alt="Description">  
<img src="L11machine.png" width="50%" alt="Description">  
<img src="L11layer_thickness.png" width="50%" alt="Description">  
<img src="L11supports.png" width="30%" alt="Description">  
<img src="L11Time_volume.png" width="50%" alt="Description">  


## Post-Processing  



For post-processing, washing took five minutes, curing took 10 mins at 60 degrees Celsius, and the removal support took less than five minutes since my part wasn't very big. The curing made the part sturdier but didn't hurt the bending of the arms or the fit, and the dimensional accuracy was very good, and the hook and arm fit almost perfectly with very little wobbling from the clearance as intended. The surface finish was smooth despite some leftover support material.  

## Validation  

The snap-fit worked surprisingly well considering common difficulty with SLA printing and my small print size.  

<img src="valid1.jpeg" width="50%" alt="Description">  
<img src="valid2.jpeg" width="50%" alt="Description">  
<img src="valid3.jpeg" width="50%" alt="Description">  

## Lessons Learned  

There are more specifications and vulnerabilities to be aware of with SLA printing compared to FDM, and the printing has more possibility to go wrong based on how the pre processing is executed. The print angle is of the most importance to the outcome of the print, and should be kept at above 30 degree. My main difficulty was in accommodating for the small size of my part and ensuring there were no failures. I took about 10 hours on this assignment in total, and used very little resources as I only had to print once at a small size.  
