---
title: "Top-Down Modeling Prosthetic"
excerpt: "Ultrasound probe holding prothetic"
header:
  teaser: /assets/img/pliers_header.jpg
gallery:
  - image_path: assets/img/open pliers.jpg
  - image_path: assets/img/closed pliers.jpg
  - image_path: assets/img/plier concept.jpg


---

## About

Ellie is a nurse specializing in adult care at Vanderbilt University Medical Center. She often needs to draw blood from patients, and an ultrasound may be necessary to locate a suitable vein. Ellie uses her right hand fully, but her left hand lacks the joints above the metacarpals. Without these bones, she cannot grasp an ultrasound probe. She has tried using tape to secure the probe, but it often slips or comes off before she can locate a vein. Ellie needs a device that holds the probe securely against her palm without restricting her movement. She also requested a design that works with both large and slim probes. 


## Modeling Approach and Component Geometry

I began by modeling the hand plate, which rests against Ellie’s palm and wraps over the top of her hand for additional support. I created it first because the two probe holders attach to it. A rounded extrusion allows the probes to slot into place and rotate 90 degrees. At the base, a hinge connects the plate to a ball joint, allowing wrist movement. Modeling the plate first helped me determine the hinge diameter and position the ball joint relative to Ellie’s wrist while considering comfort and range of motion. 

The hand plate’s geometry was driven primarily by the contour of Ellie’s palm. I took initial measurements from the 3D model, then refined the shape through assembly iterations and fit checks on Ellie’s hand. I kept the plate a fixed width to simplify 3D printing and reduce the support material required. The two probe holders accommodate the large and slim probes. I based their geometry on the circumference of each probe’s narrowest section, where the holder locks into place. 


## Design Rationale

I chose this design to give Ellie a stable, secure hand plate while preserving as much movement as possible with a simple mechanism. A ball joint offered a straightforward way to allow side-to-side and back-and-forth motion. 

## Testing and Observations

During testing, I found that the required clearance varied depending on whether a part needed to move or fit securely. Sagging during printing caused some parts intended to fit securely to become loose, while the size constraints made support material impractical. The hand plate itself was stable and secured well to Ellie’s hand, and the ball joint allowed movement without causing discomfort. Ellie said she would prefer to remove the wrist attachment and have the probe attach solely around her hand. She also requested that the probe rotate 90 degrees away from her palm. These observations suggest that the plate’s wrap over the top of the hand improved stability, but the attachment and hinge need redesigning. In a future iteration, I would add loops on either side of the plate so it secures around the back of the hand rather than the wrist, and rotate the hinge 90 degrees so the probe lifts vertically instead of horizontally. I would also replace the two interchangeable straps with a Velcro closure to make adjustment easier and reduce the number of separate components. 


## Limitations and Future Improvements

One limitation of the current design is that changing the straps to accommodate different probes is difficult. With more time, I would replace the interchangeable straps with a Velcro closure and test whether it makes adjustment and probe changes easier. I would also evaluate the redesigned hand loops and hinge orientation to confirm that they improve fit and allow the requested range of rotation. 


## Skin-Contact Material and Wipe Compatibility

I chose clear resin for the skin-contact surface because it captures fine detail, allowing the part to contour closely to the hand. However, its brittleness may be a limitation, and I cannot assume suitability for prolonged skin contact or compatibility with disinfectant wipes. Before regular use, I would consult the manufacturer’s guidance and test the material with the intended wipes. I would also consider switching to a biocompatible resin with mechanical properties similar to Clear V5 resin, then verify its comfort, durability, and cleaning compatibility. 


## Gallery

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfb94e2442cd4884f7?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>

{% include gallery caption="Prosthetic" %}





