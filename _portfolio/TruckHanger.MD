---
title: "Generative Design SLS Truck Hanger"
excerpt: "Generative design SLS truck hanger with integrated motor mount."
header:
  teaser: /assets/img/Aluminum Rendering.png
gallery:
  - image_path: assets/img/Aluminum Rendering.png
  - image_path: assets/img/hanger_on.png
  - image_path: assets/img/hanger_off.png

---

## Generative Design and Powder Bed Fusion

Powder bed fusion (PBF) and generative design work especially well together: generative design creates structures that meet specified constraints—such as load requirements, materials, and manufacturing limits—while PBF can produce complex, lightweight geometries without support materials that conventional processes can't easily make. This pairing can reduce part count and assembly complexity while preserving required performance. Because of these benefits, both the automotive and aerospace industries have utilized generative design and PBF. 

Recently, GE Aviation redesigned a turbine center frame with Autodesk and produced the part using metal PBF. The original assembly reportedly contained about 150 parts; the redesign consolidated them into a single component and reduced weight by about 34%. GE used generative design to explore and optimize the component’s geometry, then produced it with the A.T.L.A.S. machine, currently the largest metal powder printer of its kind. The consolidation reduced the number of components and associated assembly operations. ([Autodesk’s GE Aviation case study](https://www.autodesk.com/autodesk-university/class/Taking-Generative-Design-Next-Level-LARGE-Jet-Engine-Component-2022)) 

Porsche also used generative design and PBF to create a 3D-printed housing for an electric drive intended for small-series production. Engineers used generative design to integrate several components, including bearings, heat exchangers, and the oil supply system, into a more compact structure. The product was manufactured using laser metal fusion (LMF), a powder bed fusion process in which a laser selectively melts layers of aluminum alloy powder. By integrating multiple functions into a single housing and incorporating lightweight lattice structures, Porsche reduced housing component weight by about 40% while doubling stiffness in highly stressed areas. The integration also eliminated about 40 assembly steps, cutting production time by about 20 minutes. This product demonstrates how generative design and PBF can work together to consolidate components, improve structural performance, and reduce manufacturing complexity. ([Porsche – Electric Drive Housing from a 3D Printer](https://newsroom.porsche.com/en/2020/innovation/porsche-protoype-small-production-electric-drive-housing-3d-printer-23235.html)).

## Generative Design Benefits and Constraints 

Generative design can be incredibly useful, but its results depend on how you set it up.  In my SLS Truck design, the software found non-intuitive load paths, merged the hanger and motor mounting into a single part to minimize components, and reduced the mass from 256g to 178g in AlSi10Mg. 

But, as stated above, the algorithm does exactly what it is told and nothing more. When obstacles were incomplete or absent, the software built material onto the bearing seats and filled the motor mounting holes, even though they were registered as preserved geometries. Each correction took significantly more time than with traditional designs because you had to either rerun the software or check for interference and make small manual edits. Additionally, AI-generated designs may produce geometries that look structurally sound but don't meet the precise tolerances or manufacturing requirements needed for production. This becomes particularly challenging with the organic shapes and intricate lattice structures common in generative design.

Because of this, generative design is most useful for low-volume, high-value parts where weight matters most, such as aerospace brackets, motorsport components, and medical implants. It is also valuable early in a project to show where material should go. For a mass-produced skateboard truck, I would use it to guide a cast design rather than print every hanger.


## Loads and Constraints

Applying the correct load cases in your generative design is essential for successful printing. The algorithm places material solely based on the forces and constraints that you create. Depending on your goal, the software will often remove any material not needed for the part’s functionality. Therefore, an incomplete or inaccurate case can produce a part that lacks essential material, leading to real-world failure. Conversely, overestimating the loads causes the opposite problem. The algorithm adds material to resist forces that will never occur, making the part heavier than it needs to be and defeating the purpose of generative design.

The forces in my design are all essential to the product's functionality. The most obvious force is the rider’s weight. For this, I assumed the rider’s weight is 90 kg, which is about the weight of the average adult man. I then split this weight between the two hangers and multiplied it by 2.5 to account for bumps and pushing. The hanger also has to hold the motor while it drives the wheel, so I applied the Flipsky 6374’s 8 N·m torque and the belt tension it creates. Finally, it has to survive turning (carving), accelerating, and braking, so I added a sideways carving force, plus traction and braking forces, at the axle. I kept the safety margin at a safety factor of 2 to account for the uncertainty using estimated loads. I also separated the forces into load cases for accelerating, braking, and carving instead of applying everything at once, since a rider never experiences all of these at the same moment. This revealed that braking is the most demanding case for the motor-side arm because belt tension and braking force pull in the same direction. The process could be improved by replacing estimates with real data.

## Aluminum vs. Steel

Aluminum and steel produced similar visual results but different functional results. The steel outcome used about 15% less material than the aluminum; however, because steel is nearly three times as dense, it weighed 442 g compared to only 178 g for the aluminum. The steel was much stiffer, deflecting only 0.082 mm versus 0.235 mm, and reached a safety factor of 15 compared to aluminum's 7. However, both safety factors far exceeded the required 2, indicating the solver reached its minimum thickness before the material's strength became the limit. As a result, steel's extra strength could not reduce the part's weight. Compared to the original hanger and solid plate, the AlSi10Mg (aluminum) part weighs about 256 g and is about 30% lighter. For a skateboard truck, AlSi10Mg is the better choice: it is lighter and still strong enough to support the loads and constraints. As a result, I printed the aluminum part using nylon powder to test fit. 



## CAD Model

### Aluminum Design
<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfd77ab7a77f9e6f22?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>

### Steel Design
<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfcf96f337d173f4c4?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>


## Forces and Rationale

| Name of Force | Magnitude | Location Applied | Rationale |
| --- | --- | --- | --- |
| Rider Weight | 550 N per axle end (1100 N total) | Both axle ends, as bearing loads directed toward the deck | 90 kg rider split between two trucks, multiplied by a 2.5 dynamic factor to account for bumps and pushing |
| Motor Torque Reaction | 8000 N·mm (+8000 N·mm accelerating, −8000 N·mm braking) | Motor mounting holes, around the motor shaft axis | Reported torque of the Flipsky 6374 motor; the motor body twists against the mount as it accelerates or brakes the wheel |
| Turning | 880 N total (440 N per axle end) | Both axle ends, as a remote force at the wheel contact patch, 45 mm below the axle |During turn the wheels push sideways against the road with about half the rider's weight|
| Traction | 390 N | Motor-side axle end, directed forward | Motor torque (8000 N·mm) × 2.2 pulley ratio ÷ 45 mm wheel radius; the road pushes the wheel forward during acceleration|
| Regenerative Braking | 390 N | Motor-side axle end, directed backwards | Same calculation as traction with the motor braking; the road pushes the driven wheel backward |


## Gallery

{% include gallery caption="Truck Hanger Gallery" %}

[Truck Hanger In Action GIF](https://youtu.be/EJ4L16Xy5Gw?si=iFq07p7QpE6kpp0-)



