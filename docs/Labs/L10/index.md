# L10 - RC2 Sliding Fit Design and Verification

## Objective

In this lab we are suppose to create a design with a sliding fit using the SLA printer

## Research and Modeling Principles

RC 2 sliding fits have more clearance than a RC 1 sliding fit. It allows smooth sliding without much room for it to  move around. Usually they are seen with a hole and shaft but it can be used in many different ways such as a container with a lid. These fits are not meant for continuous high speed rotations but for more in and out motions such as a piston. The clearance I went with for my design was +0.00025 and -0.00055. I chose this clearance because I felt it would leave me with enough room to move it around but stay in place when needed. 

Some real life uses of a RC 2 sliding fit are hydraulic and pneumatic valves and pistons. These have to have a tight seal so no fluid or air passes through but has to have enough clearance to slide smoothly. Another example is guide pins, and alignment blocks in machines where these parts have to constantly be accurate for machines to run smoothly but also slide in and out repeatedly without any room for error. RC 2 sliding fits are very important and are in so many different machines. 

When using the resin printer the SLA material shrinks anywhere from 1.5% and 8%. This impacts different fits and the overall design of the CAD. The material shrinks when it is getting cured in the UV light. When designing a SLA part using an RC 2 sliding fit it is important to put tolerances in your design because you want to have a smooth transition without leaving room for too much movement. 

## CAD Design

For my design I decided to make a box with a lid that slides into place. First I made the basic box design. As I was designing I realized it would be hard for me to find the right tolerances because the RC 2 tolerance ranges are for more shafts. 

<img width="742" height="752" alt="Screenshot 2026-11-02 102212" src="https://github.com/user-attachments/assets/169c364e-6d47-41a1-84f9-aeca97d5632f" />

<img width="563" height="450" alt="Screenshot 2026-11-02 114511" src="https://github.com/user-attachments/assets/957090da-380d-4de3-8530-c4f351cad1fe" />

Here is my original design

I switched to a design with the same thought process but changed the shape. Instead of a container shaped like a box I decided to make a cylindrical container. 

<img width="632" height="472" alt="Screenshot 2026-11-02 114932" src="https://github.com/user-attachments/assets/328df920-8b59-4d0e-bb0a-39006e331bbc" />

<img width="543" height="597" alt="Screenshot 2026-11-02 120931" src="https://github.com/user-attachments/assets/326c8a4a-4f35-4402-96f7-37312adff8b8" />

<img width="255" height="871" alt="Screenshot 2026-11-03 101348" src="https://github.com/user-attachments/assets/fc0996eb-e904-44f2-aacd-b21c7c4e797a" />

First I made the container itself.

<img width="495" height="473" alt="Screenshot 2026-11-03 101501" src="https://github.com/user-attachments/assets/81879907-ef42-4c30-92f7-c46f8bae0414" />

<img width="485" height="497" alt="Screenshot 2026-11-03 101522" src="https://github.com/user-attachments/assets/4c8a86db-eb5a-4af0-9bc8-ca3d277bdcd2" />

<img width="437" height="502" alt="Screenshot 2026-11-03 101528" src="https://github.com/user-attachments/assets/3884e787-af8c-4e77-9357-ff7a138dfba8" />

<img width="310" height="415" alt="Screenshot 2026-11-03 101803" src="https://github.com/user-attachments/assets/5c96a693-1520-4bce-b4df-891ec5e80ea5" />

Then I made the lid that would slide into the container. I used the tolerances as discussed in the research. I also made the walls thin to allow for the restriction of 20 mL of resin. 

<img width="775" height="831" alt="Screenshot 2026-11-03 101824" src="https://github.com/user-attachments/assets/86a542f7-d3ea-4749-b053-663f1deef965" />

This is the final design

## Preprocessing and 3D Printing

<img width="1002" height="1002" alt="Screenshot 2026-12-02 115431" src="https://github.com/user-attachments/assets/a04d8a08-3c12-45b5-9405-78eb8b163b33" />

This is what the design looks like in preform before any changes. 

<img width="1911" height="965" alt="fd84964a-3dec-4a1f-a6d2-2adfdd7be3b7" src="https://github.com/user-attachments/assets/ba04a056-f0d2-4797-83d0-15568daf708a" />

Since we had to print in groups of three this is what the designs looked like in preform all together. There were holes placed in some of the sides of the container to allow for the print to be more smooth and not blow out. 

<img width="418" height="560" alt="ed9ed0ae-415f-456a-b5ee-08f7c9637e13" src="https://github.com/user-attachments/assets/4110f502-abf4-4676-bbac-e20158002082" />

After the print was done the designs had to be removed from the platform using the scraper and taking off the supports. 

<img width="416" height="557" alt="9b198209-570f-4964-acce-d74c8af53a62" src="https://github.com/user-attachments/assets/0ed416c1-3127-4e27-8640-eb6e6a7c7a4d" />

Next the parts had to be placed in an alcohol bath to get rid of any extra resign on the parts. 

<img width="415" height="562" alt="5ee0f555-368c-40f8-9823-28028dcbd596" src="https://github.com/user-attachments/assets/61dcc27a-d427-4a70-b825-ebef0a3a8c05" />

Lastly they had to go through the curing process to harden. 

## Fit Test

Unfortunately my part broke in half because the walls were too thin but before it broke the tolerances were not correct and the sliding fit worked but not very well. The fit was too tight so it was hard to get the lid on and off. Also the way that the lid was positioned in the SLA printer the supports were on the sliding part of the lid. To find a quick solution for this I tried sanding it down this helped get rid of the supports and made the lid actually fit. However I was told by the professor that this was not acceptable. 

## Communicate

I learned many lessons throughout this assignment. One lesson I learned was how to read the tolerances and figure out which one would best fit my design. The biggest lesson I learned was that SLA printing can shrink and this is very important when designing. When curing the design this made the fit really tight. If I had to change what I did in this project I would change the tolerances to be bigger so that this puts in account for the shrinkage. I would also change the positioning of the actual part in the printer.

This assignment took roughly 6 hours. 
