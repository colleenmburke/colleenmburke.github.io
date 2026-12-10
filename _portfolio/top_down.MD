---
title: "Ultrasound Probe Holder"
excerpt: "A custom ultrasound probe holder designed for an ER nurse’s limb difference."
header:
  image: /assets/img/ultrasound_header.jpeg
  teaser: /assets/img/ultrasound_header.jpeg
   
---

## Project Overview

This project focuses on the design and fabrication of an ultrasound probe holder for Ellie, a Vanderbilt ER nurse with a limb difference in her right hand. Top-down modeling was used to design the probe holder around Ellie’s limb, in conjunction with models of two different ultrasound probes.

<br>

## Introduction and Need

Ellie, an ER nurse at Vanderbilt, requested a custom ultrasound probe holder adapted to her limb difference. She uses her left hand to guide a wire or needle while holding the probe in her right hand. Currently, she typically tapes the ultrasound probe to her wrist, which has several limitations: the probe is not adequately secured to her wrist, it takes time to apply and set up, and does not provide a professional appearance. A more permanent solution could improve her ability to perform ultrasounds.

Design requirements for the solution included:
-	Fits both probe sizes
-	Compatible with germicidal wipes
-	Uses a material suitable for skin contact, where applicable
-	Allows for probe insertion with ultrasound cord attached to the top

Before design work began, Ellie’s limb was cast in plaster and imaged to create a 3D scan of her arm. The two ultrasound probes she uses were modeled in CAD based on images of each probe. These three models were to drive a hybrid design in Fusion 360.

<br>

## Iteration 1
**Design**

The vision for my first design was a clamping mechanism, where two arms would clamp around the ultrasound probe from the outside to secure it. I chose this because I wanted to ensure universal compatibility with various probes while offering a widely accessible modular solution.

This design was fully fabricated from PLA, and I chose polymer printing for several reasons. PLA is compatible with germicidal wipes – expected to degrade only minimally over time – and considered suitable for skin contact. Further, polymer printing is a widely available and inexpensive additive fabrication method. If the holder is lost, damaged, worn down, contaminated beyond cleaning, or needs adjustment, it is important that Ellie can access a replacement quickly. With polymer printers widely available at Vanderbilt and beyond, this is the most accessible option. The holder will not be under extreme mechanical stress, so more advanced and stronger fabrication methods, such as resin or powder printing, are not absolutely necessary for that reason.

I also wanted to offer universal compatibility with ultrasound probes. Ellie identified two specific models that she typically uses, and I could have designed a separate adapter for each. However, separate adapters would require her to carry both and switch between them, making them easier to lose and their attachment mechanisms more likely to wear down over time. If the hospital acquired a new machine or probe, or if she moved hospitals, she would also need a new adapter designed. For these reasons, I wanted to create one holder that could adapt to probes of different sizes.

I chose not to allow rotational motion around an axis during scanning because I thought it could make the device more prone to wear. In my experience taking ultrasounds, greater resistance and less probe movement are preferable – allowing motion around an additional axis could introduce unintended movement, making it difficult to see a needle or probe beneath the skin.

To accomplish the clamping feature of the arms, I needed to implement a component permitting rotational motion. While I initially considered using a TPU-printed spring component in this design, I set that option aside with concerns about mechanical durability during stress and ability to achieve the desired motion. Instead, I looked into off-the-shelf components, and landed on torsion spring, which convert linear motion into rotational motion. I developed the final design around one central 180-degree torsion spring, actuating the clamping motion of two arms rotating around a central point while keeping both arms controlled along the same axis.

![Torsion springs](/assets/img/torsion_spring_angles.jpg)

I designed the base to seat the torsion spring and connect to a commercial watch band. I chose a commercial band because it is suitable for skin contact, has already been proven for use, can be adjusted in size, and can be replaced easily. I then designed two arms, each of which seats one end of the torsion spring. 

Finally, I designed a lid to cover the spring inside the base and hold the assembly together. The final four components were assembled, with the lid press-fitting into the base for a secure connection.

<br>

**Top-Down Modeling**

Top-down modeling was used to design the four PLA components, as well as a representative spring component (since the exact CAD model was not available). Although the design was not modeled primarily to fit Ellie’s limb or the ultrasound probes exactly, the components were designed using As-Built Joints to ensure compatibility with one another and to make revisions easier through parametric modeling. The geometry of the base and arms was driven by the need to seat the torsion spring and provide a clamping motion around probes of different sizes. The lid was designed to cover the spring and hold the assembly together.

Once I had completed an initial design, hybrid modeling made it easier to visualize the device on Ellie’s wrist and assess its compatibility with the different probes. However, the design’s performance still needed to be validated, as it depended largely on the spring’s resistance and on whether the arms could provide an adequate opening and clamping force for probes of different sizes.

<br>

**Testing and Discussion**

The device seemed to be able to achieve the clamping motion during testing and fixate to the wrist, but it did not seem to hold the ultrasound probes very well. I think this was likely due to multiple factors, with the most evident being the poor fit of the probe-contacting parts of the arm to the curved probe geometry (which differed among probes) and the inadequate strength of the spring to achieve a secure fit around the probes. At this time, while it may have been possible to adjust the design to accommodate a stronger spring, I decided to shift gears and pursue a different path since I had doubts that such a spring would achieve the desired hold without excessively increasing the overall size of the device.

<table>
  <tr>
    <td align="center">
      <img src="/assets/img/iteration1_open.jpeg" alt="Open First Iteration Image" width="500">
    </td>
    <td align="center">
      <img src="/assets/img/iteration1_closed.jpeg" alt="Closed First Iteration Image" width="500">
    </td>
  </tr>
</table>

<br>

**Interactive Fusion 360 Model**

The interactive Fusion 360 model of the first iteration is embedded below:

<iframe src="https://a360.co/3XyNZIn"
        width="800"
        height="600"
        allowfullscreen="true"
        webkitallowfullscreen="true"
        mozallowfullscreen="true"
        frameborder="0">
</iframe>

<br>

## Iteration 2
**Design**

I then decided to pivot to a different design that was more form-fitting to Ellie’s wrist. I wanted to maintain universal compatibility for the same principles as before while moving away from a spring-based model. For these reasons, I chose to make a base holder that was fitted around Ellie’s hand, capable of seating a variety of probe sizes, with flexible straps to secure the probe to it.

I chose to use powder printing for the form-fitting base piece. Powder printing enables support-free fabrication while maintaining skin and wipe compatibility, making it advantageous over resin printing, and a relatively high degree of dimensional accuracy, making it advantageous over polymer printing. Powder prints are also somewhat flexible and maintain a high elongation before break, which would permit some motion of the wrist without breaking the device.

I used the same silicone strap to attach the device to Ellie’s wrist and fit a probe base component around her hand. I then created arms in the two sides of the probe to make a carriage while keeping them wider than the larger probe, in case Ellie was faced with even wider probes in the future. I created loop holes on the left side of the base component with corresponding pins on the right side, then designed a strap that could be threaded through the bottom of the loop holes with adjustable fixation to the corresponding pin (somewhat like an Apple Watch band).

<br>

**Top-Down Modeling**

Top-down modeling was used more explicitly in this iteration. Rather than designing the base to fit Ellie’s hand exactly, I wanted to leave a little extra room so it might be more comfortable. I also considered that her hand, like fingers generally, may swell or contract slightly in humid or cold conditions. Her hand may also have been colder than usual during casting, which could have caused it to shrink. For these reasons, I scaled the hand model up by 105%, making it 5% larger than the original casting.

I grounded the model of Ellie’s hand and used it to create an offset for the base. To do this, I extruded a box into the hand model, combined the two, and filleted the edges. This gave the top of the base a smooth appearance while allowing the bottom to follow the shape of her hand.

I also used top-down modeling with the larger probe to guide the size of the hand base and side arms, as well as to design the strap so that it would interface well with the base.

<br>

**Testing and Discussion**

Before testing the device on Ellie, I explored a few different methods for fabricating the custom strap. I initially used Formlabs Flexible 50A resin to print straps that were 1.25 mm thick. I chose resin printing to achieve high dimensional accuracy while allowing the strap to stretch and hold the device securely. When I tested the device with mock probes, the straps tore at the attachment points. To address this, I printed several more straps: one 1.2 mm thick and one 1.8 mm thick, both in TPU 95A, and one 2 mm thick in Flexible 50A resin (see image below).

I then tested the new straps to see which would fit best. At this point, the base piece had already been powder printed, so I did not have time to remake it. The loop holes in the original design were intended for a strap about 1.3 mm thick, but I wanted to try thicker straps and thought their flexibility might allow them to fit securely. I first tested the 1.2 mm TPU 95A strap and found that it provided a good range of motion and attached securely, so it seemed like a good fit.

However, when I removed the bottom strap, I broke one of the pins on the powder-printed base. Since there was not enough time to reprint the base, I could only use one strap when testing the device on Ellie. This was workable, but not ideal, as the probe had been quite secure with both straps. I also tried to thread the other straps - the 1.8 mm TPU 95A strap and the 2 mm Flexible 50A strap - through the loop holes, but neither would fit. I did not test the Flexible 50A strap on the pin holes, but I found that it tore fairly easily when pulled by hand, despite being thicker.

<table>
  <tr>
    <td align="center">
      <img src="/assets/img/iteration2_mockprobe.jpeg" alt="Mock Probe Iteration 2 Image" width="500">
    </td>
    <td align="center">
      <img src="/assets/img/iteration2_teststraps.jpeg" alt="Iteration 2 Test Straps Image" width="500">
    </td>
  </tr>
</table>

I then tested the device on Ellie. She liked that it was form-fitted to her hand. The probe was somewhat loose during testing, which was mostly due to the missing strap. The device was relatively easy for Ellie to put on and take off. She also noted that she wanted more wrist movement, which was limited by the powder-printed base.

![Ellie wearing iteration 2](/assets/img/iteration2_Ellie.jpeg)

After testing, I revisited the CAD design. The main weakness of the previous model was the small size of the pins, which caused one to break. I made the pins larger to make them less prone to breaking. To match the larger pins, I also needed to enlarge the holes in the strap. I was concerned that larger holes would weaken the strap by bringing them too close to its edge, so I made the strap wider as well. This meant enlarging the loop holes in the base.

If I were to reprint the straps, I would want to explore using a slightly more durable resin, such as Flexible 80A, and adding texture to the bottom face to help the device hold more securely. I would also want to explore printing the base in Formlabs Biomed Durable Resin, which could address the design’s limitations: it provides some range of motion, can be printed without supports, offers high dimensional accuracy, and is skin- and germicidal-wipe-safe.

<br>

**Interactive Fusion 360 Model**

The interactive Fusion 360 model of the second iteration is embedded below:

<iframe src="https://a360.co/4jMr7N1"
        width="800"
        height="600"
        allowfullscreen="true"
        webkitallowfullscreen="true"
        mozallowfullscreen="true"
        frameborder="0">
</iframe>
