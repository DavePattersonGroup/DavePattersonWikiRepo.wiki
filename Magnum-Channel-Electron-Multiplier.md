# Channeltron installation and first-time use guide.

Channeltron is an amplifier of the signal based on the creation of an avalanche of electrons at the
output in response to each particle (electron, ion, XUV-X-ray-gamma photon) at the input. If the energy
of the initial particle is enough, it will generate one or more secondary electrons, which will multiply to
up to 10exp(8) electrons at the output. Output electrons are picked up by the anode (usually a simple
metal plate) and create a pulse easily visible by an oscilloscope in the connecting wire (for 50 Ohm input
around 1-5 mV).

Channeltron is made from lead glass reduced by hydrogen at an elevated temperature at
the surface. If left for a very long time on air (months), the re-oxidation process will take place and the tube
surface will be non-conducting again. The best way to keep channeltron after opening (1 year in factory
package is OK, this is the warranty return period) is to put channeltron in dry nitrogen or a rough vacuum
(10exp(-2) Torr or lower). In such conditions, the channeltron may be kept indefinitely. If channeltron has
a coating like CsI, MgF2, KBr, the moisture will recrystallize them on humid air very fast (CsI in around 1
hour) so the channeltron with coating should be placed under dry nitrogen or rough vacuum conditions
immediately upon arrival (the factory package is not completely water vapor inpenetrable) and kept
there till time to install in the chamber. Water vapor from the air will re-crystallize the coating, and channeltron will
work like a not-coated one (still working without problem, but detection efficiency will be like not coated
at all).

Channeltron will work only at high vacuum (for one-channel 10exp(-5) Torr or better, for
spiraltrons like Magnum or spiraltron below 7exp(-4) Torr). The channeltron for maximum pressure
(poor vacuum) is Megaspiraltron, which is designed to work up to 10exp(-3) Torr or below. Channelton
needs high voltage to work, so a high voltage power supply is necessary (up to 3 kV, which would be the
maximum voltage for all types of channeltrons).

Each channetlron has an easy-to-recognize shape with the cone:

<img width="567" height="255" alt="image" src="https://github.com/user-attachments/assets/8eb57457-aab0-4b9c-a407-cef1f8e604f6" />

The input particle should strike the cone to generate an avalanche of electrons at the output. In many
cases, the channeltron has connections attached to the tube (strap lines). The most common case is three
connectors (the closest to the cone is input, in the middle output, and at the second end of the tube anode):

<img width="271" height="180" alt="image" src="https://github.com/user-attachments/assets/5083e28f-a3db-4a57-9c64-b98427f4b2d9" />

Sometimes the channeltron, like Magnum, has no connectors or only one; it is designed to be installed
into the commercial mass-spectrometer, and the connection is made by the wires touching the body of
the channeltron:

<img width="242" height="227" alt="image" src="https://github.com/user-attachments/assets/22d294a5-95b9-4ead-8f76-9b254fd4686f" />

The same detector with strap lines attached.

<img width="645" height="415" alt="image" src="https://github.com/user-attachments/assets/b65368e6-27a9-4748-aef6-aa2df1b7157d" />

The channeltron may be mounted on a vacuum flange, and in this case, the connections are on the air side:

<img width="353" height="320" alt="image" src="https://github.com/user-attachments/assets/250715c4-b96c-4ad6-8782-2bc37df9d6bc" />

Other ways to mount channeltron may include attaching them to the PC board (high vacuum
compatible) like this:

<img width="465" height="287" alt="image" src="https://github.com/user-attachments/assets/9e9d9540-fdfb-415d-ae62-8c95f6c86c52" />

This mounting includes a very short transition to the SMA connector and allows a 5 ns pulse out from CEM
5901.

Channeltrons may be mounted hanging on the wires – they are light enough not to break the straps.
Once channeltron is mounted inside the high vacuum, the resistances may be checked. Between the
input and output, the resistance is 60-100 MOhms (for non-extended dynamic range channeltron), and
for extended dynamic range, it may be up to 5 MOhms. No resistance below ~5 Mohms is possible;
Something is wrong if it is below. The anode before any connection should be completely isolated.

The easiest connection is for photons and positive ions:

<img width="518" height="260" alt="image" src="https://github.com/user-attachments/assets/b9f9a565-8357-474e-bb7e-8f0d21b7f020" />

The first resistor of 1 Mohms is for safety – to prevent damage to the high voltage power supply in the case
of any short circuit. The first capacitor is for faster recharging of the surface after each pulse. The
resistor at the anode is 50 Ohms for an undistorted pulse and may be larger (if it is much larger than 50
Ohms, say 1 kOhm, the pulse is stronger, but ringing is inevitable).

For the initial start, the high voltage of -2000 to -2200 V is recommended. In this case, on the oscilloscope
connected to the anode, the pulses should be visible (around 1-2 mV in amplitude). Those are dark
pulses, and in the absence of the input signals, they are between one per minute and one per second. If
the ionization gauge is on, the number of pulses is larger, and turning the ionization gauge on and off may
allow one to see the response of the channeltron to positive ions. If the chamber has a viewport of any type
(even borosilicate), the channeltron may be responding to the light (each incandescent lamp has a small
admixture of UVA light, and the channeltron will be responding to it). If the UVC hand-held lamp (used for
sterilization and very popular after coronavirus) is brought near the viewport, the counts may go up to
hundreds per second. Maximum voltage is 3000 V.

For negative ions and electrons, the capacitive coupling is necessary. Here is a schematic for the negative
particles:

<img width="697" height="444" alt="image" src="https://github.com/user-attachments/assets/22127e22-edaa-4370-bb1f-b920ec9fa00a" />

The example of a capacitive coupler is here:

<img width="626" height="472" alt="image" src="https://github.com/user-attachments/assets/7ce4e16e-a154-4244-9fb6-f304f0b559d4" />

There are two high-voltage rated capacitors here - one for signal, and the second one is between the SMA
connector bodies. One capacitor only creates the ringing.

The example of the pulse as observed on an oscilloscope is below

<img width="764" height="495" alt="image" src="https://github.com/user-attachments/assets/81826997-1924-499d-9504-c9287d6a2baa" />

<img width="533" height="649" alt="image" src="https://github.com/user-attachments/assets/37cdba1c-d5e6-4bde-b8b8-3ff01eccd489" />

Typical amplitude would be around 100 mV in 50 Ohms input. Width of around 20 ns because of the
propagation along the wire in a vacuum (if you are using wires up to the exit for vacuum).

Below is the typical gain curve for a pulse counting channeltron:

<img width="330" height="426" alt="image" src="https://github.com/user-attachments/assets/2a8c8d1c-dafa-4425-ac62-11a41e90941b" />

For more details about how channeltron operates and mathematics beyond the avalanche development
and propagation, as well as experimental tricks to measure pulse width, eliminate ringing, and estimate
detection efficiency, see the dissertation (free on the Internet):

Photoionisation detection or single 87Rb-atoms using channel electron multipliers (uni-muenchen.de)

https://edoc.ub.uni-muenchen.de/13632/1/Henkel_Florian_Alexander.pdf