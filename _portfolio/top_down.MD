---
title: "Ultrasound Probe Holder"
excerpt: "A custom ultrasound probe holder designed for an ER nurse’s limb difference."
header:
  image: /assets/img/hemorrhage_website.png
  teaser: /assets/img/hemorrhage_electronics.png
   
---

## Project Overview

This project focuses on the design and fabrication of an ultrasound probe holder for Ellie, a Vanderbilt ER nurse with a limb difference in her right hand. The device is designed to fit two different ultrasound probes and consists of four individually printed polymer components as well as a torsion spring.

## Introduction and Need

Ellie, an ER nurse at Vanderbilt, requested a custom ultrasound probe holder adapted to her limb difference. She uses her left hand to guide a wire or needle while holding the probe in her right hand. Currently, she typically tapes the ultrasound probe to her wrist, which has several limitations: the probe is not adequately secured to her wrist, it takes time to apply and set up, and does not provide a professional appearance. A more permanent solution could increase her capacity to perform ultrasounds.

Before design work began, Ellie’s limb was cast in plaster and imaged to create a 3D scan of her arm. The two ultrasound probes she uses were modeled in CAD based on images of each probe. These three models were used in a hybrid design in Fusion 360.


## Design

My first design decision was the method of fabrication. I chose polymer printing for several reasons. The material was considered compatible with germicidal wipes and was expected to degrade only minimally over time. It was also considered suitable for skin contact, so Ellie could wear the device without concern about skin irritation. Most importantly, I chose polymer printing for its reproducibility. It is a widely available and inexpensive additive fabrication method. If the holder is lost, damaged, worn down, contaminated beyond cleaning, or otherwise unusable, it is important that Ellie can access a replacement quickly. The holder will not be under extreme mechanical stress, so more advanced and stronger fabrication methods, such as resin or powder printing, are not necessary for that reason.

I then considered whether to design the holder for universal compatibility with ultrasound probes. Ellie identified two specific models that she typically uses, and I could have designed a separate adapter for each. However, separate adapters would require her to carry both and switch between them, making them easier to lose and their attachment mechanisms more likely to wear down over time. If the hospital acquired a new machine or probe, she would also need a new adapter designed. For these reasons, I wanted to create one holder that could adapt to probes of different sizes.

I chose not to allow rotational motion around an axis during scanning because I thought it could make the device more prone to wear. In my experience taking ultrasounds, greater resistance and less probe movement are preferable – allowing motion around an additional axis could introduce unintended movement, making it difficult to see a needle or probe beneath the skin.

To enable universality, I was inspired by bicycle phone holders, where the edges stretch to form around the phone, holding it in place. I wanted to implement a similar design, where the holder would secure the ultrasound probe from multiple sides. I considered printing something similar in TPU, but decided against it, as achieving the right amount of stretch while maintaining use over the time are more challenging than a rigid polymer material.

I then considered a pliers-like design, with an arm on each side of the probe and a spring mechanism to hold it in place. I also considered TPU for a spring component in this design, but set it aside for the same reasons. Instead, I looked into off-the-shelf components, including torsion springs, which convert linear motion into rotational motion. My initial plan used two arms, each controlled by its own torsion spring. However, keeping the holder naturally closed in that design would require a 270-degree spring, which is not commonly available.

[![Torsion Springs](/assets/img/torsion_spring_angles.jpg)]

I therefore returned to the initial idea and developed the final design around one central 180-degree torsion spring. The spring actuates the clamping motion of two arms rotating around a central point. I used a 180-degree torsion spring with a 1 mm thickness and a 9 mm outer diameter to provide an adequate range of motion. This design reduces the number of components by using one spring instead of two, relies on a more readily available part, and keeps both arms controlled along the same axis. This helps keep the probe centered between the arms rather than allowing it to sit at an angle if one arm extends farther than the other.

I designed the base to seat the torsion spring and connect to a commercial watch band. I chose a commercial band because it is suitable for skin contact, has already been proven for use, can be adjusted in size, and can be replaced easily. I then designed two arms, each of which seats one end of the torsion spring. Finally, I designed a lid to cover the spring inside the base and hold the assembly together.

The final four components – the base, two arms, and lid – were printed in PLA. I used glue to attach the lid to the base.


## Top-Down Modeling

Top-down modeling was used to design the four PLA components. Although the design was not modeled primarily to fit Ellie’s limb or the ultrasound probes exactly, the components were designed using As-Built Joints to ensure compatibility with one another and to make revisions easier through parametric modeling. The geometry of the base and arms was driven by the need to seat the torsion spring and provide a clamping motion around probes of different sizes. The lid was designed to cover the spring and hold the assembly together.

Once I had completed an initial design, hybrid modeling made it easier to visualize the device on Ellie’s wrist and assess its compatibility with the different probes. However, the design’s performance still needed to be validated, as it depended largely on the spring’s resistance and on whether the arms could provide an adequate opening and clamping force for probes of different sizes.


## Discussion

During testing, the design performed as expected.

The design has several limitations. It does not permit probe rotation around an axis, which could limit its use. Additionally, because the lid is glued in place and an opening remains around the arms, ultrasound gel or other objects could get trapped inside. Finally, the design uses commercial off-the-shelf components, such as a watch band, which require additional parts.

If I had more time, I would explore more advanced and robust clamping designs and forces. I would also make greater use of Ellie’s limb scan to develop a more customized solution.


## Interactive Fusion 360 Model

The interactive Fusion 360 model of the assembly is embedded below:

<iframe src="https://a360.co/4i2Bq0g"
        width="800"
        height="600"
        allowfullscreen="true"
        webkitallowfullscreen="true"
        mozallowfullscreen="true"
        frameborder="0">
</iframe>

## Instructions for Assembly

1.	Print the four components – the base, two arms, and lid – in PLA, then remove any supports.
2.	Insert each arm into the appropriate end of the torsion spring, orienting the arms so they can rotate upward when pulled apart.
3.	Insert the spring-and-arms assembly into the base.
4.	Apply glue to the base faces above and below the arm seating area.
5.	Place the lid on top of the base.
6.	Allow the glue to dry.
