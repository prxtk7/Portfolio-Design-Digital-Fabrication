#  Exercise 7: 3D Printing



##  Overview
This exercise covered the full digital fabrication pipeline, starting with an introduction to parametric Computer-Aided Design (CAD) in Onshape and ending with the design, preparation, and fabrication of a functional 3D printed accessory.

Before the lab session, I worked through a self-study module to get familiar with the basics of parametric modelling and the Onshape platform. These introductory lessons gave me the grounding I needed to build a design of my own before moving on to slicing and Fused Deposition Modelling (FDM) 3D printing.

Once the training was complete, I designed a small desk accessory: a cable clamp built to keep a phone charging cable held in place on a desk instead of sliding around or falling off the edge. The finished model was exported for manufacturing, prepared using QIDI Studio, and printed on the lab's 3D printers.

This exercise was my first hands-on run through the entire engineering workflow, from an initial concept, through CAD modelling and print preparation, to testing a physical, manufactured part.


---


###  Designing the Accessory

With the CAD fundamentals covered, the next stage of the exercise was to design a small functional accessory suitable for additive manufacturing. The lab guidelines encouraged a practical object that could be manufactured efficiently while staying within the specified material constraints.

Rather than design something purely decorative, I wanted to make something I'd keep using afterward. My phone charging cable is constantly sliding off my desk or getting tangled with whatever else is lying around, so I decided to design a small hook-style clip that grips onto the edge of the desk, with a loop built into the body that the cable threads through to keep it anchored at that spot.

This kept the project focused on a clean, minimal part that solved a genuine everyday annoyance while staying well suited to FDM 3D printing.


###  Turning the Idea into a Model

Although the finished design looks simple, getting there took a few passes. Before modelling in Onshape, I sketched out a rough concept, thinking through how the hook would need to grip the edge firmly enough to stay put on its own, while the loop needed to be sized so a cable could be threaded through without being loose enough to slide back out.

Since this was my first real design task in parametric CAD, turning that idea into a fully defined 3D model was one of the more challenging parts of the exercise. Getting the hook depth and the loop diameter to work together — one dimension affecting how the other behaved — meant the design came together gradually through a few rounds of adjustment rather than in one attempt.

As I got more comfortable with Onshape, I became more confident using sketches, dimensions, and extrusion features to shape the model. One of the most useful aspects of the parametric workflow was being able to adjust dimensions — like the loop diameter or the depth of the hook — without rebuilding the whole design, which made it much easier to test different proportions before settling on the final geometry.

####  Sketches of the design

<img width="600" height="376" alt="Designing the Clamp" src="https://github.com/user-attachments/assets/fa62deec-b5eb-4283-b6ef-bb7d3c416863" />


###  Refining the Fit

As the design progressed, the focus shifted from just producing something printable to producing something that would grip the desk edge reliably and hold a cable steady through daily use. That meant a few rounds of adjustment to the hook and loop dimensions.

The main challenge was making sure the hook depth matched the edge it was meant to clip onto, while keeping the loop just tight enough to hold a cable snugly without making it awkward to thread through. Changing one dimension often meant re-checking the other, since the two features share the same small body.

Although these iterations occasionally felt slow, they were the only way to actually catch problems — a dimension that looked fine on screen sometimes only revealed itself as too tight or too loose once I checked it against the real desk edge and the cable it needed to hold. Working from a physical reference rather than eyeballing a proportion on screen made a real difference to how quickly the design converged on something that fit.

####  Development of the CAD model in Onshape

<img width="659" height="386" alt="Refined fit" src="https://github.com/user-attachments/assets/62f75a8b-0329-4e67-afbc-09fc04fdccc6" />


###  Export, Slicing, and Print Orientation

Once the geometry was finalized, I exported the model from Onshape in STEP format. The STEP file kept the design editable for future changes and for 3D printing. The finished part came out to a compact 25.4 × 9.5 × 6.35 mm envelope — small enough that material use was never really a concern, more a question of getting the fit right.

I brought the file into QIDI Studio to finish preparing it for printing on a QIDI Q2 Printer. I set the part flat on the build plate, which meant no support material was needed, and used a 0.2 mm layer height with 2 perimeter walls and 15% infill in PLA — enough to keep the small part solid without over-building it. The slicer estimated the job at 15 minutes 50 seconds, using about 1.05 g of filament—roughly 35 cm, which I checked against the exercise's material limit before submitting the job as a 3MF file.

####  Preparing the accessory for fabrication using QIDI Studio

<img width="960" height="568" alt="QIDI Slicing" src="https://github.com/user-attachments/assets/da1970ed-6a13-473d-95ef-63171577a716" />


###  First Print

After the design files were submitted, the clip was fabricated using the lab's FDM printer. Since printing was carried out separately during the lab session, I picked up the finished part a few days later to check it over.

Seeing the physical part for the first time was genuinely satisfying, since it marked the point where the design stopped being just a CAD model and slicer preview and became something real. Holding the printed clip made it clear how directly the choices made throughout modelling — the hook depth, the loop diameter, the overall size — carried through into the finished part.

The printed clip matched the CAD model closely, right down to the compact 25.4 × 9.5 × 6.35 mm size, which confirmed that the full workflow, from modelling through slicing to fabrication, had come together the way it was meant to.

####  The completed 3D printed cable clamp

<img width="400" height="480" alt="3D Printed Cable Clamp" src="https://github.com/user-attachments/assets/ddd9693b-c22a-420f-8486-51a59e0d1dab" />


###  Putting It to the Test

I test-fitted the clip onto the edge of the desk as it was designed for, and the hook grips firmly on its own without needing anything else to hold it in place — a good sign that the depth and geometry of the hook had been sized correctly.

Since then, I have been using it on my desk with an actual phone charging cable threaded through the loop. In daily use, it functions flawlessly: the cable stays securely anchored at the edge instead of sliding off or tangling with other items on the workspace. The fit is absolutely perfect, with both the loop and hook geometry aligning seamlessly with the desk and cable to achieve its intended purpose beautifully.

####  The clamp test-fitted onto the edge

<img width="400" height="480" alt="Cable clamp on Desk Edge" src="https://github.com/user-attachments/assets/44e2658b-a586-4607-ba49-2099630ae120" />


###  Observations
- This exercise introduced me to the complete digital design and additive manufacturing workflow, building my confidence in parametric CAD and 3D printing from the ground up.
- Working through Onshape built genuine confidence with professional CAD software; ideas like feature-based modelling and dimension-driven design went from unfamiliar to intuitive through hands-on practice.
- The hook depth and cable loop dimensions proved to be the most critical design parameters, directly affecting how securely the clamp attached and retained the cable.
- Achieving a functional design required several iterations, with repeated adjustments based on real-world testing rather than relying solely on the CAD model.
- The project reinforced that successful engineering design depends on continuous refinement, where print settings, material choices, and practical testing are just as important as the CAD geometry itself.


---


##  Conclusions
This exercise successfully introduced the end-to-end additive manufacturing workflow, guiding me from initial CAD modeling in Onshape through print preparation in QIDI Studio to final fabrication and evaluation. Beyond software proficiency, the project highlighted the importance of design iteration, manufacturability, and the relationship between digital geometry and physical parts. It demonstrated how a simple concept can become a practical, real-world solution through systematic testing and refinement, establishing a solid foundation in the complete engineering pipeline from concept to finished product.



---
