# Final Project

## Objectives

The purpose of this project is to incorporate things we have learned from this semester to solve a real world problem. For this project we have to use two of either SLA, Laser Cutter, and/or the FDM printer. We will go through the spiral design process that will bring us to our final product. 


## Part 1

### Research

#### Spiral Design Process

In the spiral design process there are four main components:

1: Planning - In this stage you are finding all of the goals, requirements, and limits for the project. 

2: Risk Analysis - This stage is where you will look at alternative solutions and list the pros, cons, and any conflicts you may have. 

3: Engineering - In this part of the process you will now design, prototype, and test based on what you learned in the previous two steps. 

4: Evaluation - This is the final step of the process and this is where you will present what your problem is and everything you have learned. You will also present your prototype and all the testing you have done. You will then get feedback on everything. 

The reason it is called the spiral design process is because it doesn't necessarily mean that after you go through the steps that you will have your final design. You will more than likely have to keep repeating the process over and over until your final project is fine tuned. 

#### FDM Anisotropic

The reason the FDM printer produces anisotropic parts is because it stacks on top of each other rather than being one solid part. A hot layer is being placed on top of a already cool layer so it is not fusing together. There also could be air gaps between layers. This is why orientation is so important, it is important to align the tensile and bending loads perpendicular to the z-axis. Different materials also matter. For example in this class we have used PETG and PLA. PLA is more brittle but it melts at a low temperature. PETG is stronger but it is less elastic. 

#### SLA Shrinkage

When using the resin printer the SLA material shrinks anywhere from 1.5% and 8%. This impacts different fits and the overall design of the CAD. The material shrinks when it is getting cured in the UV light. Different materials can change how much it shrinks. However they can be more or less stable at the same time. When designing a SLA part and it has a snap fit or a sliding fit it is important to put tolerances in your design. SLA is more brittle and will not bend easy. It is important to think about wall thickness in this case. 

#### Laser Cut Kerf

When using a laser cutter, the material is getting burnt and dissipates. This means that when the design is getting printed things could be too loose or misaligned. To compensate for kerf it is useful to print out a test piece and then measure what you designed the dimension to be and what it actually is. Then you need to put tolerances in your design so the print does not fail. Another method is to use layer mapping so that you can create custom offsets for the different edges. 

### Problem Definition

#### Wheelchair

People who are in wheelchairs have no room to hold stuff when getting from place to place. Especially if they have to move their wheel chair by themselves. There hands are preoccupied and the only place to put something is in their laps. Using their lap is unstable and can also be unsafe. Things such as bags, water bottles, and so much more. Carrying these things can require additional help but what if they are by themselves or want to be more independent. 

#### Buggy disaster

When you are in a grocery store people tend to bring in a bunch of stuff with them such as a purse, phone, wallet, keys, and a lot more stuff. There is little room to put this stuff in the cart especially if you have a full cart of stuff. Not only is it unorganized and hard to find things different things fall through the holes constantly and they don't tend to stay in one spot. 

#### Desk unorganized

My at home desk can get super crowded when I am trying to do different projects, study, or even just get cluttered from everyday life. I have pens, cords, decorations and everything in between scattered on my desk and even just thrown into drawers. When my desk is like this I feel like a mess and I feel like it drains my focus every time I sit down to do work. 

### Problem Solution

The problem I chose to solve is the buggy disaster. I plan on making an attachment to the cart that will act as a table, have a cup holder, and a pen holder. This will make all of your items more organized and not fall out of the cart. It will also allow you to have some more room inside the cart. I want to solve this problem because I often see people dropping things out of their cart or getting flustered because their stuff is buried under groceries. 

### Concept Development

### Testing Critical Features

In my design I have two features I need to test before fully printing them. One is a sliding fit to extend out my design and to compensate for any difference in cart dimensions. The other is another sliding type fit so the cup holder can attach and reattach. When doing these test I scaled down the designs for time. 

The first one I tested was the extension. I made a basic T design and a box that it will slide through. 

<img width="707" height="677" alt="Screenshot 2026-11-20 011814" src="https://github.com/user-attachments/assets/fe7f1d1a-6f0d-431a-9e3e-292f67a811d8" />

<img width="510" height="427" alt="Screenshot 2026-11-20 012206" src="https://github.com/user-attachments/assets/bd80f0cc-540d-495e-aa97-1909e523b511" />

This design worked out really well and the dimensions allowed it to slide smoothly and allow for the T to have enough room at the end to attach a strap in the final design. 

<img width="3024" height="4032" alt="IMG_1899" src="https://github.com/user-attachments/assets/c8435ef8-bef3-4c51-96e9-b9a1c63bf198" />

<img width="3024" height="4032" alt="IMG_1915" src="https://github.com/user-attachments/assets/f0910fdd-b477-43f5-b17a-00443afe7081" />


In my design I wanted to be able to remove the cup holder for ease of storage. For this part I thought it would be interesting to experiment with a different type of sliding fit I have not done before. For this fit the cup holder will have extensions that go into the base of the board and twist to hold in place. 

<img width="693" height="857" alt="Screenshot 2026-11-20 022041" src="https://github.com/user-attachments/assets/35808f48-31fe-4b1e-bb84-6b4b8ba80b30" />

<img width="805" height="622" alt="Screenshot 2026-11-20 025236" src="https://github.com/user-attachments/assets/e7a4ff40-9d81-4fa0-858e-547c5e090946" />


This design in theory worked out really well. During printing I made it too small and in result the supports would not come out of the hole. 

<img width="3024" height="4032" alt="IMG_1913" src="https://github.com/user-attachments/assets/ba73be82-f887-4129-bed9-db37bf81cbdc" />

<img width="3024" height="4032" alt="IMG_1914" src="https://github.com/user-attachments/assets/0f3e367c-4782-4db6-bb09-a5a56c2a8e2c" />


### Video

https://github.com/user-attachments/assets/037a8c0e-740c-469b-8dc8-3be5591582cd


## Part 2

### Feedback

In my feedback I was told that I needed to add sides to my design so that way nothing rolls off the side. It was also brough to my attention that I needed to probably print it in different parts and in this case I need to make sure the part stay together. They said that it would make it easier for the user to carry it around and it is too big to print in the 3D printers available. 

### Refinment

The feedback I received was very valuable to my project. To accommodate for this I will be adding a little wall to the sides of the platform. I will also be adding screw holes that extend down from each piece of the table. I will be making it in 4 different parts so that it is easy to carry and I will be able to print the parts in the 3D printer. Overall I will have 6 separate parts to put together and I plan these will hold together using nuts and blots because of ease of access. 

### Model

The first thing I printed was the hook using the SLA printer. I wanted to use a 3 pronged hook that allowed it to hold multiple things. I also decided for this to be the part that uses the resin printer because I needed it to be more sturdy and have a higher yield strength. Below is the process I used for the hook design. 

<img width="718" height="677" alt="Screenshot 2026-11-24 094843" src="https://github.com/user-attachments/assets/6e10b779-409e-4b14-8710-17ee68fe80cb" />

First I started out by making the basic shape of one of the prongs.

<img width="763" height="636" alt="Screenshot 2026-11-24 095615" src="https://github.com/user-attachments/assets/5003c333-3a71-453a-9e07-ebf92c120998" />

<img width="925" height="901" alt="Screenshot 2026-11-24 095704" src="https://github.com/user-attachments/assets/e53db212-8bf8-4580-9c5d-fd240e274702" />


Then I revolved it to make it a full circle and added a hole for a screw to fit into. 

<img width="1162" height="782" alt="Screenshot 2026-11-24 100646" src="https://github.com/user-attachments/assets/7316473c-e5de-497e-9905-942c0c14fd18" />

Then I made three separate cuts to make the three prongs. 

<img width="633" height="797" alt="Screenshot 2026-11-24 101348" src="https://github.com/user-attachments/assets/26df0df4-dab5-45b7-aca9-071a64bb8d88" />

Finally I added fillets to make sure it was smooth. 

The next part I made was the 4 parts of the platform itself. I will explain all 4 parts by using the bottom left part so I am not repeating myself for all 4 parts.

<img width="877" height="783" alt="Screenshot 2026-11-23 002530" src="https://github.com/user-attachments/assets/3f2730fd-c096-4387-a0b4-1724c2767246" />

First I made a rectangle to be the size I wanted. 

<img width="816" height="972" alt="Screenshot 2026-11-23 002541" src="https://github.com/user-attachments/assets/ab6f7a94-b30f-4f80-a06b-ba2eb17aa37e" />

Then I added the walls that were recommended to me in my feedback. 

<img width="1130" height="937" alt="Screenshot 2026-11-23 002619" src="https://github.com/user-attachments/assets/17923a1b-5162-4dcc-950a-baae5234362b" />

I wanted to make the walls smooth since people will be rubbing their arms against it and it looks better aesthetically. 

<img width="472" height="923" alt="Screenshot 2026-11-23 012746" src="https://github.com/user-attachments/assets/473cad40-b7e9-44a0-b09c-bf940fe162a5" />

I then made the extension to the bottom of the different parts in order for them to connect. 

<img width="1258" height="602" alt="Screenshot 2026-11-23 002628" src="https://github.com/user-attachments/assets/a52665b5-7a67-496a-8c1a-8ecfbd46cf53" />

<img width="563" height="750" alt="Screenshot 2026-11-23 020422" src="https://github.com/user-attachments/assets/2e410e4c-4604-4d61-80b8-2cd2177b55ae" />

For the bottom right portion I did the same process however I added a hole to put the bag holder I made. 

The top right was made the same way as the bottom left.

<img width="658" height="792" alt="Screenshot 2026-11-23 032524" src="https://github.com/user-attachments/assets/adc9fc10-317a-47b0-bb84-5040aed214c8" />

The top left was made with the cup holder design I made in the testing phase.

At the last minute I decided to add sliders back to the project as extenders. Since it was last minute I forgot to take pictures of the progress. 

### Prints

<img width="427" height="712" alt="Screenshot 2026-11-23 014116" src="https://github.com/user-attachments/assets/f5bfc34a-1fb4-41d2-9164-ba7a0cd71d17" />

<img width="452" height="472" alt="Screenshot 2026-11-23 014109" src="https://github.com/user-attachments/assets/bb1c5fed-2ae2-42d3-8b2c-1a6bdb463c21" />

<img width="510" height="1017" alt="Screenshot 2026-11-23 014129" src="https://github.com/user-attachments/assets/d930bee7-b3a2-4095-ab43-1ef9f25d7d60" />

This is the PrusaSlicer settings for the bottom left part the top right also had the same settings and time. 

<img width="470" height="623" alt="Screenshot 2026-11-23 020625" src="https://github.com/user-attachments/assets/c84d2af1-4e49-48fd-b09d-98cd0b1f231d" />

<img width="501" height="1011" alt="Screenshot 2026-11-23 020643" src="https://github.com/user-attachments/assets/a98d84f5-9a7f-4f7a-b2e1-640b5061458c" />

<img width="447" height="465" alt="Screenshot 2026-11-23 020628" src="https://github.com/user-attachments/assets/4ba449d2-d8d0-4cdb-9cf1-6bde05e477c3" />

Bottom right

<img width="408" height="751" alt="Screenshot 2026-11-23 045106" src="https://github.com/user-attachments/assets/932182e6-2f2c-4b0b-a780-df7ccee493cc" />

<img width="496" height="1012" alt="Screenshot 2026-11-23 045117" src="https://github.com/user-attachments/assets/403b3ce0-040a-4726-9239-da91e917b588" />

<img width="436" height="471" alt="Screenshot 2026-11-23 045111" src="https://github.com/user-attachments/assets/ef47045b-4a46-448e-ba24-8cf13675ad0b" />

Top left

### Final Results



<img width="3024" height="4032" alt="IMG_1923" src="https://github.com/user-attachments/assets/74c86638-c68a-4211-b5a7-5e712935ddf8" />

<img width="3024" height="4032" alt="IMG_1924" src="https://github.com/user-attachments/assets/4f0bde49-e6e9-4d8b-a345-487e52d11f15" />

Hook

<img width="3024" height="4032" alt="IMG_1921" src="https://github.com/user-attachments/assets/b3ced3b2-ffab-4529-a009-2193b185907c" />

<img width="3024" height="4032" alt="IMG_1922" src="https://github.com/user-attachments/assets/d821d0c8-96ce-4a49-8301-33fc081987e8" />

Bottom Left

<img width="3024" height="4032" alt="IMG_1925" src="https://github.com/user-attachments/assets/b93e6de4-7f71-431e-952e-652eef1e47d1" />

<img width="3024" height="4032" alt="IMG_1926" src="https://github.com/user-attachments/assets/82621cb7-69ac-4ea0-a1e5-b7bfe383effa" />

Bottom right

<img width="3024" height="4032" alt="IMG_1918" src="https://github.com/user-attachments/assets/4653362d-2622-42bb-94fa-cacfd94eebf6" />

<img width="3024" height="4032" alt="IMG_1917" src="https://github.com/user-attachments/assets/54e5ce21-cb3a-4498-815b-3fa46982bf31" />

Cup attachment

<img width="4284" height="5712" alt="IMG_1928" src="https://github.com/user-attachments/assets/224c1e38-8fb2-43ca-acc4-087f9cd68a98" />

<img width="4284" height="5712" alt="IMG_1929 (1)" src="https://github.com/user-attachments/assets/1c96f4bb-f22a-4f25-a5ac-6684ab49585a" />

### Reflection

Overall this project took me over 12 hours, between part 1 and part to and the total print times. During this project I used all of the tips and tricks I learned throughout the semester and utilized them to making something useful. 

