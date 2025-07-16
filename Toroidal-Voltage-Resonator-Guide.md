# Introduction 

The issue of having a desired voltage that differs from available voltage sources can be solved with transformers. Although they can be purchased, it may be challenging to find one that meets your specific needs. Thankfully, they are simple enough to make. This guide focuses specifically on powdered micrometal toroidal transformers with resonant frequencies from 1 MHz to 8 MHz.

# What is a Transformer?
[Basic schematic of a transformer]: #
<div align="center">
<img width="350" height="251" alt="image" src="https://github.com/user-attachments/assets/2a533172-116a-4c9c-bf3a-a0662592e8f5" />

*Basic schematic of a transformer*
</div>

A transformer is a device that transfers electrical energy between circuits. They take in a primary voltage and output a secondary voltage, each one passing through its respective wire and windings. They are used to change AC voltage levels, either increasing or decreasing a secondary voltage. 
Transformers use the law of the conservation of energy, which states that energy cannot be created or destroyed. Therefore, the total power output is equal to the power input. Real transformers experience losses in output power due to factors like winding resistance, eddy currents, and heat.

# Design Considerations
## Wire Gauge

When choosing what wire gauge to use, you must take into account the expected maximum current that may pass through the wire and the wire’s current capacity.

At higher alternating current frequencies, the skin effect occurs, which increases the current density near the surface of the conductor and decreases it towards the center of the conductor. It effectively reduces the conductive area of the wire, making it so that only the skin, a region that extends a certain depth into the wire, conducts electricity. The area of the conductive skin decreases as the frequency increases, which results in an increased AC resistance throughout the wire, causing a loss in energy efficiency.

The gauge of the wire only affects the frequency at which the skin effect starts to affect the wire, since higher-gauge wires begin experiencing the skin effect at high frequencies when compared to lower-gauge wires.

[Skin effect diagram]: #
<div align= "center">
<img width="196" height="168" alt="image" src="https://github.com/user-attachments/assets/354a12e0-7857-4594-b805-7b3288d357b3" />

*Cross-section of a conductive wire experiencing the skin effect*
</div>

In general, the wire gauge does not significantly affect the performance of the transformer if it is operating safely within the wire’s current capacity. At high frequencies, the difference in skin depth between wire gauges that are close in size (e.g., 20-gauge and 24-gauge) is negligible. To effectively mitigate the skin effect, Litz wire is recommended. 
Core Material

Different core materials operate at different frequencies and can withstand different strengths of magnetic fields before becoming magnetically saturated.
	
Magnetic saturation occurs when the externally applied magnetic field cannot increase the magnetization of the material further. Magnetic remanence is the material's tendency to maintain a magnetic field after an external magnetic field that was applied to it has dissipated. When combined, these effects can create a permanent magnet. If these fields are unwanted, they result in decreased power efficiency.

The core material that will be used in this guide is a micrometal powdered iron, which demonstrates high saturation values and a frequency range between kHz and MHz. Thanks to the properties of the material, magnetic remanence and saturation are not a concern.

# Toroidal Transformers
[Schematic of a toroidal transformer]: #
<div align="center">
<img width="654" height="245" alt="image" src="https://github.com/user-attachments/assets/3ad791c4-8781-4b70-91bc-349fd7afdb22" />

*Schematic of a toroidal transformer*
</div>

Transformer cores come in different shapes according to the required functionality of the transformer. For our purposes, a toroidal core will be used, as it has high energy efficiency and is simplest to construct. 

# Significant Parameters in a Toroidal Transformer
## Number of Windings
The ratio of the number of secondary and primary windings affects the secondary voltage, the resonant frequency, and the quality factor. The change in secondary voltage is predicted by:

[Ratio between primary and secondary voltage, and primary and secondary turns]: #
<div align="center">
<img width="137" height="65" alt="image" src="https://github.com/user-attachments/assets/708812d3-f8eb-4716-b8c0-c473023737fe" />
</div>

[Different number of windings of toroidal transformers photo]: #
<div align="center">
<img width="620" height="208" alt="image" src="https://github.com/user-attachments/assets/91685653-11a9-4d1e-89f5-4cee5a7075aa" />

*32 secondary windings (left) and 16 secondary windings (right)*
</div>

## Secondary Windings Coverage
The angle covered by the secondary windings affects the resonant frequency, the quality factor, and energy efficiency. 

[Different area coverage of toroidal transformers photo]: #
<div align="center">
<img width="614" height="203" alt="image" src="https://github.com/user-attachments/assets/f72cb2ca-3046-45ea-89f7-41e9523b8d4a" />

*Maximum secondary winding coverage (left) and 180° of secondary winding coverage (right)*
</div>

## Length of Wire
The length of the wire, which includes the wire in the windings, affects the resonant frequency, quality factor, and energy efficiency.

[Different length wires of toroidal transformers]: # 
<div align="center">
<img width="734" height="143" alt="image" src="https://github.com/user-attachments/assets/32d9d786-0a2f-4b60-b788-06b1d385b9e1" />

*Shorter secondary wire (top) and longer secondary wire (bottom)*
</div>

## Toroid Size
Toroid size affects the resonant frequency and the efficiency. 

[Different-sized cores of toroidal transformers]: #
<div align="center">
<img width="618" height="203" alt="image" src="https://github.com/user-attachments/assets/1ceee001-4ad8-4ed7-af9e-60d985866307" />

*Large toroid core (left) and smaller toroid core (right)*
</div>

## Distance Between Primary and Secondary Windings
The distance between the primary and secondary windings affects the energy efficiency.

[Different distances between primary and secondary coils on a toroidal transformer]: #
<div align="center">
<img width="620" height="203" alt="image" src="https://github.com/user-attachments/assets/e1d57976-197f-4e04-ac18-5de7e490144b" />

*Large (left) and small (right) distances between primary and secondary windings*
</div>

## Relationships Between Parameters and Qualities of Transformer

[Table showing the trends of the qualities of transformers as the parameters are changed]: #
<div align="center">
<img width="721" height="651" alt="image" src="https://github.com/user-attachments/assets/f7c9a5ef-392a-4431-8f68-599d4a5cc3aa" />
</div>

# Data on Different Transformers

## Resonant Frequencies and Quality Factors for Different Numbers of Secondary Windings (Toroid with inner radius 1.2 in. and outer radius 2 in., 2 primary windings)

[Resonant Frequencies and Quality Factors for Different Numbers of Secondary Windings (Toroid with inner radius 1.2 in. and outer radius 2 in., 2 primary windings)]: #

<div align="center">
<img width="739" height="598" alt="image" src="https://github.com/user-attachments/assets/6ae4728a-69e1-48d4-9d02-d159f65383f8" />
</div>

<div align="center">
<img width="400" height="276" alt="image" src="https://github.com/user-attachments/assets/e646144d-8e86-463e-92b7-7f1192fc275c" />
</div>

## Resonant Frequencies and Quality Factors for Different Lengths of Secondary Wire (Toroid with inner radius 0.55 in. and outer radius 1.05 in., 2 primary windings)

[Resonant Frequencies and Quality Factors for Different Lengths of Secondary Wire (Toroid with inner radius 0.55 in. and outer radius 1.05 in., 2 primary windings)]: #
<div align="center">
<img width="757" height="276" alt="image" src="https://github.com/user-attachments/assets/9a708984-e610-4cff-96be-4efbe96c176b" />
</div>

## Voltage and Efficiency for Different Numbers of Secondary Windings (Toroid with inner radius 1.2 in. and outer radius 2 in., 2 primary windings)


<div align="center">
<img width="723" height="722" alt="image" src="https://github.com/user-attachments/assets/42dbaa03-a662-4fc5-8a83-731865819e6d" />
</div>

<div align="center">
<img width="401" height="313" alt="image" src="https://github.com/user-attachments/assets/4672ad33-e81c-45a8-b681-4ce11afa02c3" />
</div>

## Voltage and Efficiency for Different Numbers of Secondary Windings (Toroid with inner radius 0.55 in. and outer radius 1.05 in., 2 primary windings)
<div align="center">
<img width="723" height="354" alt="image" src="https://github.com/user-attachments/assets/616b8081-ddcc-4d7c-9a5b-3607c0d46d6e" />
</div>

# How to Make a Step-Up Toroidal Transformer

## Materials Needed
* Micrometal Powdered Iron Toroid core 
* Insulated copper wire
* Wire cutter
* Wire stripper

## Designing Process
Before making the transformer, you should know what these values should be:
* Secondary voltage
* Resonant frequency
* Quality factor

If you want a specific secondary voltage, then you need to choose the right ratio of secondary to primary windings by using
 
[Ratio between primary and secondary voltage, and primary and secondary windings]: #
<div align="center">
<img width="137" height="65" alt="image" src="https://github.com/user-attachments/assets/708812d3-f8eb-4716-b8c0-c473023737fe" />
</div>

If you want a high resonant frequency, you will want to maximize the secondary winding coverage as well as minimize the number of secondary windings.
To achieve a low resonant frequency, you will want to minimize the secondary winding coverage as well as maximize the number of secondary windings.
To achieve large quality factors, a high number of secondary windings and a low area coverage by the windings are desirable.
Low quality factors are achieved with a low amount of secondary windings, as well as high area coverage by the windings.


# Example: Building a Toroid Step-Up Transformer
For this guide, I will walk through the process of making a step-up toroidal transformer. I will try to achieve these qualities:
* Secondary voltage is ten times greater than the primary voltage.
* Resonant Frequency at 1 MHz
* Q value around 100

Since the secondary voltage will be ten times greater than the primary voltage, this means the ratio of secondary windings to primary windings should equal ten. This is given by:

[Ratio between primary and secondary voltage, and primary and secondary windings]: #
<div align="center">
<img width="137" height="65" alt="image" src="https://github.com/user-attachments/assets/708812d3-f8eb-4716-b8c0-c473023737fe" />
</div>

However, because the transformer will most likely not be operating at 100% energy efficiency, the ratio of secondary to primary windings will need to be higher than 10. I will account for this design consideration at the end, since adjusting the number of windings affects the secondary voltage more than anything else.


Since the specifications call for a low resonant frequency and a high quality factor, I will recall the following trends to make decisions in the design:
Resonant frequency decreases as: 
** Toroid size decreases
Secondary wire length increases
Winding coverage decreases
The number of secondary windings increases
The quality factor increases as:
Toroid size decreases
Secondary wire length decreases
Winding coverage decreases
The number of secondary windings increases

* Resonant frequency decreases as: 
  * Toroid size decreases
  * Secondary wire length increases
  * Winding coverage decreases
  * The number of secondary windings increases
* The quality factor increases as:
  * Toroid size decreases
  * Secondary wire length decreases
  * Winding coverage decreases
  * The number of secondary windings increases

The ideal design would therefore have a small toroid, a long secondary wire length, low winding coverage, and a large number of secondary windings. However, you can only condense a finite amount of windings into one area, so we will have to use the large toroid. Additionally, while wire length does play a role in the resonant frequency and quality factor, it is not as effective as the number of windings.

To keep things simple, I’ll focus on the number of secondary windings and their coverage. I’ll also only use a primary voltage of 1 volt (peak to peak).

## First Iteration
<div align="center">
<img width="629" height="238" alt="image" src="https://github.com/user-attachments/assets/509cc2b7-61f5-4495-9a5f-6001fe9a1e7b" />
</div>
The resonant frequency is a bit too high, so I’ll try decreasing the secondary windings’ coverage.

## Second Iteration
<div align="center">
<img width="632" height="236" alt="image" src="https://github.com/user-attachments/assets/f90503d7-9232-41b1-b7c4-b2931cfcf288" />
</div>
Due to the thickness of the wire and the space on the toroid, 300° was the least amount of coverage I could achieve on the windings. Next, I’ll increase the number of secondary windings

## Third Iteration
<div align="center">
<img width="632" height="599" alt="image" src="https://github.com/user-attachments/assets/09379fe0-2d43-46e9-bed6-7af93d98695c" />
</div>

This appears to be the maximum amount of winding I can fit onto the toroid with 20-gauge wire. At this point, I can decrease the resonant frequency by increasing the length of the wire. However, this will likely not have a significant enough effect to get the resonant frequency down to 1 MHz. For this reason, I will construct another toroidal transformer using 24-gauge wire with the hopes that more windings can fit onto it.

## Fourth Iteration
<div align="center">
<img width="628" height="234" alt="image" src="https://github.com/user-attachments/assets/e4d7b9f7-c927-42a9-8aaa-83e635be5c35" />
</div>

We’re getting closer to our desired qualities! Next, I’ll increase the number of secondary windings.

## Fifth Iteration
In this design, I used tape to keep the windings in place. 

<div align="center">
<img width="630" height="577" alt="image" src="https://github.com/user-attachments/assets/fd1b2751-ecf2-4d9e-98b8-6764178a18c6" />
</div>

This result is close enough to our desired qualities. There are some key takeaways from this:
* The most effective way to get a low resonant frequency is by adding lots of secondary coils
* Increasing the length of the wire isn’t incredibly effective at decreasing the resonant frequency or quality factor.
* The energy efficiency is lower when there are only two primary windings
