# Final Project – Collapsible and Portable Phone Stand  


## Part 1  

### Research  

**Spiral Design Process**  

The goal of the planning phase of the spiral design process is to understand all the requirements and know about all that needs to be completed. The design stage is for conceptualizing the project and finalize and design a basic structure with new ideas in mind. The construct phase's goal is to get a proof of concept of the product so that you can receive input and review from the client. The final evaluation phase involves evaluating risk analysis and feasibility and time estimation of the product. It also involves reviewing with the client and reiterating based on feedback.  

**FDM Anisotropic**  

Creating anisotropic parts can cause problems for parts that involve any type of load bearing, where one dimension of the part may experience the same amount of stress as another. There are ways to counter this problem involving the infill or the print layout. For example, using an infill like gyroid creates even support in 3 dimensions, if it is known that one side of the part will experience more load application it is good practice to print that side facing up or down so that the infill will support that side.   

**SLA Shrinkage**  

All resins shrink when they are cured through heat and UV. SLA also has good dimensional accuracy, better than FDM, but if a design does not account for shrinkage assembly will not work as intended or lose certain functions. From research I found that the shrinkage rate is typically 3% linearly, to compensate for this it is smart to design a part a percentage bigger than the intended design.  

**Laser Cut Kerf**  

The best way to compensate for kerf is to model a cut dimension a set amount larger. It can also impact surface finish which can impact fits between joints. Tolerances between joints can often be designed with a larger clearance because wood joints can stay together easily with friction.  


### Three Problem Possibilities  

**Xbox Controller Holder**  
I thought about creating a stand for my two xbox controllers, I have no real place for them and also loose them often. I thought about making a base with laser cut wood, and then a limited stand taking up limited space and mass, that is modeled to perfectly hold two xbox controllers. My main issue with this is that there aren't many features that require much engineering work to make better, it can be very simple and very efficient with just a wood base and FDM stand.  

<img src="Screenshot 2026-11-27 204459.png" width="50%" alt="Description">  

**Anemometer**  
An anemometer, which is three to four cups that spin and are used to measure wind speed. I really like this idea and find it very interesting, but it doesn't have a "real" use to me or anyone I know. Although it would be cool to program and build the anemometer, and to read wind speeds with my own design. It would also be too complicated to actually finish to complete functionality in my time frame.  

<img src="Screenshot 2026-11-27 204525.png" width="50%" alt="Description">  


**Portable Phone Stand**  
I cook a lot of my meals, and I also like to watch youtube on my phone while I cook, and most of the time my phone is in an annoying or hard to see location, or around food, which is unhygienic. So I want to build a collapsible and portable phone stand that I can carry between my room, kitchen, and table and fit my phone into.  

<img src="Screenshot 2026-11-27 204553.png" width="50%" alt="Description">  


### Problem Selection  

I felt that the phone stand would be in the goldilocks zone of useful and feasible considering my resources. I want to solve this issue by creating a base piece and holder piece that are connected by a pin. This will allow it to fold into itself and be easily portable. The pin can be made out of SLA resin, this is ideal because I want the pin to have a close fit and SLA has smaller, controllable tolerances that will allow me to form a good fit.  

**Video**  
https://drive.google.com/file/d/1XxPcvowsY9b2xuslMPUDSFpibi-R9fo1/view?usp=sharing  


### Concept Development  

I made a rough sketch of my intended design.

<img src="sketch1.jpg" width="50%" alt="Description">  

My intended clearance on the holes and between the holder and stand should be feasible with an SLA pin considering that the pin fit doesn't need to be close fitting and with SLA's dimensional accuracy.  

### Testing Critical Features with Prototype Base  

I wanted to test print my pins and a prototype design of the base of the holder. This will allow me to get a feel for the size and shape of the phone stand and test the clearance of the holes.  


**Pin models:**  
I wanted the pins to match in the middle of the holder's hole and press fit in the middle to stay intact. So I made a fit with a 0.02 in clearance, I wanted to make a large clearance because the "hole" part of the fit would shrink during curing. The pins themselves are 0.290in.  

<img src="pin1.png" width="50%" alt="Description">  
<img src="pin1_key1.png" width="50%" alt="Description">  
<img src="pin2_lock1.png" width="50%" alt="Description">  
<img src="pin1_final.png" width="50%" alt="Description">  
<img src="pins_print1.png" width="50%" alt="Description">  

The pins were printed with clear resin.  


**Base model:**  

I made the base wide with a large surface area, I thought this would be good for weight and be supportive for the counter weight of the phone. The holes in the base are 0.310in. This would be a 0.02in clearance between hole and shaft, this would be a larger clearance after the shafts shrink. I based this fit off of my RC2 fit SLA print which was tight and would be ideal for my design intention, although it would be different because the hole portion will be FDM. Since this is mainly intended for a test, I wanted to see how loose or tight this fit would be and how I should adjust.  

<img src="base_prototype.png" width="50%" alt="Description">  
<img src="base_proto_print.png" width="50%" alt="Description">  

<img src="base_fail.jpeg" width="50%" alt="Description">  



**Results:**  

The fit between the pins and hole on the base was quite loose and was functional but I would've preferred it to be tighter for control on opening or closing. The biggest issue was the fit between the pins, which was much too tight, and during assembly as I was trying to force the two pieces together one of them chipped. This means I would need to increase the clearance and possibly use grey resin, which is more ductile than clear resin.  

<img src="chipped_pin.jpeg" width="50%" alt="Description">  






## Part 2


### Refinement/Remodel Based on Feedback  

**Feedback**  

<img src="feedback1.jpg" width="30%" alt="Description">  
<img src="feedback2.jpg" width="30%" alt="Description">  
<img src="feedback3.jpg" width="30%" alt="Description">  
<img src="feedback4.jpg" width="30%" alt="Description">  

I made a new sketch for my revised ideas. I also changed the holder so that it would more easily collapse into the stand for portability.  

<img src="sketch2.jpg" width="50%" alt="Description">  


Based on the feedback and testing I needed to get a better surface finish and improve my clearances, along with making a smaller base. I addressed this feedback by printing in grey resin, and increasing the clearance between the press fit of the pins and also decreasing the clearance between the pin and holes by 0.005in. This was simple to do as I had made these dimensions parametric with the idea that I may need to go back and change them.  

<img src="pin1_key2.png" width="50%" alt="Description">  
<img src="holder_hole.png" width="50%" alt="Description">  
<img src="base_revised.png" width="50%" alt="Description">  

The new base is simpler and more discrete, and is also better for portability.  

I then designed the phone holder with parametric dimensions based off measurements of my phone, the width of my phone was 3.02 in and the thickness was 0.43in. I designed the holder to be slightly smaller in height than my phone at 3.00 in, this would create a press fit and be secure to my phone, the case of my phone is slightly compressible so it wouldn't case any damage to my phone or intense bending of the holder.  

<img src="holder_base.png" width="50%" alt="Description">  
<img src="holder_sketch.png" width="50%" alt="Description">  
<img src="holder_clip_support.png" width="50%" alt="Description">  
<img src="holder_hole.png" width="50%" alt="Description">  
<img src="holder_stand1.png" width="50%" alt="Description">  
<img src="holder_final.png" width="50%" alt="Description">  

I put the pieces all into an assembly to make sure I had properly considered the dimensions of the two pieces and that nothing would interfere in unintended ways.  

<img src="CAD_assembly1.png" width="50%" alt="Description">  
<img src="CAD_assembly2.png" width="50%" alt="Description">  

**Print**  

<img src="FDM_print.png" width="50%" alt="Description">  

I used the seam tool to not allow seams on the insides of the holes to they would not interfere with my fit.  
<img src="PLA_seams1.png" width="50%" alt="Description">  
<img src="PLA_seams2.png" width="50%" alt="Description">  

<img src="print_fail.jpeg" width="50%" alt="Description">  

My thought with the stand on the back was to make it small and at a small angle from the holder so that it wouldn't protrude and make it more difficult to transport. However, after I printed the piece and attempted to use the stand, it kept falling forward with my phone in it, meaning I did not give it a large enough angle to support the weight. However, I wanted the phone to still be positioned at a little over a 90 degree angle from the base during use, so just increasing the angle enough would make it so the phone screen was point to far up. So I moved the position of the holder up, made it longer and reprinted.  

<img src="holder_stand2.png" width="50%" alt="Description">  
<img src="holder_final2.png" width="50%" alt="Description">  

### Final Prototype  

The final prototype came out quite well. The holder and base slide together very cleanly with a small clearance, and the pins had a good sliding clearance between the base and holder. My phone fit very snug into the holder and did not tip back or forth when positioned. The pins were somewhat difficult to assemble because I could not see inside the holder to view whether the lock and key parts were aligned, however I was able to fit them together. If I were to reprint I would have made a gap in the middle of the hole so it could be visible. 

<img src="pin_out.jpeg" width="50%" alt="Description">  
<img src="pin_in1.jpeg" width="50%" alt="Description">  
<img src="pin_in2.jpeg" width="50%" alt="Description">  

### Final Video  

https://drive.google.com/file/d/14yB3ik-RAN3NhIbHOXsqyBwoSuxvk_x-/view?usp=sharing  





