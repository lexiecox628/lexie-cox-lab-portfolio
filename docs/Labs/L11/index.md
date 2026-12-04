# L11- Snap Fit Design for SLA Printing

## Objective

In this lab we are suppose to create a design with a snap fit using the SLA printer

## Research and Modeling Principles

On this project, I used a cantilever snap fit, which must withstand temporary elastic strain to lock securely into a snug spot. To take the parts apart, the beam has to bend and strain once again to release. Because of this, cantilever beams require the right ratios of length, width, and thickness so they do not snap during assembly or disassembly.

Since SLA resin is much more brittle than the PLA we used previously, it does not bend as easily and is stiffer to move. Keeping this material difference in mind is critical so the beam does not exceed its elastic limit and fracture. To account for the lower flexibility of SLA, I need to design the cantilever beam to be longer and thinner, allowing it to deflect enough to clear the catch without breaking or permanently deforming.


## CAD Design

For my design I decided to make a box with a lid that snaps into place. First I made the basic box design. 

<img width="1171" height="802" alt="Screenshot 2026-11-08 103044" src="https://github.com/user-attachments/assets/701c22c9-14b4-461f-8d0a-d85fb54bd2e8" />

<img width="567" height="543" alt="Screenshot 2026-11-08 103746" src="https://github.com/user-attachments/assets/22e0f23a-62d8-47dc-8794-3435f9128bd0" />

Then I made the holes that the snap fit would go into. 

<img width="1017" height="473" alt="Screenshot 2026-11-08 104222" src="https://github.com/user-attachments/assets/c8980b4a-34b1-4a61-87d8-eb27eb54314d" />

<img width="625" height="637" alt="Screenshot 2026-11-08 104459" src="https://github.com/user-attachments/assets/31ef7a5a-609a-48d6-9ead-e7024b385da2" />

I then moved on to making the lid for my box. I made it the same dimensions  

<img width="1007" height="822" alt="Screenshot 2026-11-08 105620" src="https://github.com/user-attachments/assets/8f2cd315-b7ab-4d03-9774-02e61ba1ffdd" />

<img width="636" height="522" alt="Screenshot 2026-11-08 110052" src="https://github.com/user-attachments/assets/599ae739-bd0d-429d-b838-a7cfc1d57288" />

Then I made the basic snap of the actual cantilever snap fit beam. 

<img width="852" height="580" alt="Screenshot 2026-11-08 111127" src="https://github.com/user-attachments/assets/04282752-608b-4952-ae66-3c369c6a6714" />

<img width="427" height="807" alt="Screenshot 2026-11-08 111224" src="https://github.com/user-attachments/assets/264047ee-2cce-4f46-a745-d3f17da48910" />

<img width="1188" height="662" alt="Screenshot 2026-11-08 113143" src="https://github.com/user-attachments/assets/a7e1477d-c988-4a86-9a6d-fc9ebb3406ae" />


I realized that the holes in the box were too big and the fit would be too loose.

<img width="1210" height="491" alt="Screenshot 2026-11-08 112305" src="https://github.com/user-attachments/assets/441100fa-ca7b-4e93-8c42-78bd42f42936" />

For this assignment I thought it would be smart to make an assembly to make sure that the fit would match. 

<img width="918" height="887" alt="Screenshot 2026-11-08 113728" src="https://github.com/user-attachments/assets/8351e15b-4130-4060-ab12-eb5ea1308b77" />

<img width="648" height="575" alt="Screenshot 2026-11-08 114049" src="https://github.com/user-attachments/assets/249b30ad-4f7e-4d17-b3b1-6476e916b6d8" />

During the assembly I realized I was very off on the cantilever beam so I made the appropriate changes. 

<img width="781" height="902" alt="Screenshot 2026-11-08 120025" src="https://github.com/user-attachments/assets/ee94a66a-8e60-4547-85d8-3f985cd65570" />

<img width="782" height="917" alt="Screenshot 2026-11-08 235445" src="https://github.com/user-attachments/assets/38b10d94-9b36-4d2c-8db4-e3eb266003ea" />

<img width="787" height="921" alt="Screenshot 2026-11-08 235606" src="https://github.com/user-attachments/assets/6e3bff99-90cb-497a-8235-be06174b7c4a" />

<img width="431" height="723" alt="Screenshot 2026-11-08 235522" src="https://github.com/user-attachments/assets/5255e720-a6fe-4aef-beee-7301c76a359c" />


Then I went back to the assembly to make sure my changes were accurate. 

<img width="608" height="935" alt="Screenshot 2026-11-08 235509" src="https://github.com/user-attachments/assets/9ce4efe3-9319-4181-b5b1-00248ff7aecc" />

<img width="486" height="457" alt="Screenshot 2026-11-09 001957" src="https://github.com/user-attachments/assets/657a1408-0e53-4aef-8c1f-1a615f29aae8" />

I tested my design in PreForm and realized that I had over 20 mL of resin used so I scaled down my design in SolidWorks. This ultimately made it to where I sized it down to only 19 mL of resin. 

<img width="1007" height="1012" alt="Screenshot 2026-11-09 002134" src="https://github.com/user-attachments/assets/bf191478-a84f-4890-b07a-d05d95eea2ff" />

<img width="1018" height="726" alt="Screenshot 2026-11-09 002158" src="https://github.com/user-attachments/assets/6ecc96a8-4911-4d26-a77f-1c6de5608146" />

## Preprocessing and 3D Printing

<img width="1917" height="907" alt="9f8ca355-6d65-43a7-84a4-18710f6f2b39" src="https://github.com/user-attachments/assets/937f8ab1-9fb5-43f8-a8f0-5005e8edd645" />

Once again we had to print in a group, this was all of the parts on one plate. The orientation shown above and settings were all given from the one click setup feature. Layer height was .05 mm. SLA printing Results in an isotropic part because it does not have the gaps between layers as shown in FDM printing.

<img width="543" height="364" alt="76183238-d275-45d1-882f-a11380868264" src="https://github.com/user-attachments/assets/4af8d565-099c-48e9-a0fd-bededd8d502d" />

This is what the parts looked like inside the SLA printer after it was done. 

<img width="499" height="349" alt="cafcbb0b-48b3-4c79-9f81-d10f0d3c2be2" src="https://github.com/user-attachments/assets/50aa6eed-ed20-4b89-b2ec-4707da107206" />

Then the parts had to go into the alcohol bath.

<img width="484" height="263" alt="9912c49f-f4f8-4da5-b3e4-ab06de26614c" src="https://github.com/user-attachments/assets/1304d220-ce3b-4a27-8f1d-97310b1be3fc" />

Finally they were cured and the supports were taken off. 

## Final Fit

In the final fit I found that the arms were the perfect length and width that deformed enough to go over the sides but then went back into place in the slots. However the slots were a little too big and the lid would slide slightly.

## Communicate

In this assignment I learned that SLA material does not bend as much as when using the FDM printers. I had to make sure that my arms were the correct thickness to deform but not break. 

Overall this assignment took around 4 hours. 

