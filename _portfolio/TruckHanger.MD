---
title: "Generative Design SLS Truck Hanger"
excerpt: "Generative design SLS truck hanger with integrated motor mount."
header:
  teaser: /assets/img/pliers_header.jpg
gallery:
  - image_path: assets/img/open pliers.jpg
  - image_path: assets/img/closed pliers.jpg
  - image_path: assets/img/plier concept.jpg


---

## Generative Design and Powder Bed Fusion

Powder bed fusion (PBF) and generative design work especially well together: generative design creates structures that meet specified constraints—such as load requirements, materials, and manufacturing limits—while PBF can produce complex, lightweight geometries without support materials that conventional processes can't easily make. This pairing can reduce part count and assembly complexity while preserving required performance. Because of these benefits, both the automotive and aerospace industries have utilized generative design and PBF. 

Recently, GE Aviation redesigned a turbine center frame with Autodesk and produced the part using metal PBF. The original assembly reportedly contained about 150 parts; the redesign consolidated them into a single component and reduced weight by about 34%. GE used generative design to explore and optimize the component’s geometry, then produced it with the A.T.L.A.S. machine, currently the largest metal powder printer of its kind. The consolidation reduced the number of components and associated assembly operations. ([Autodesk’s GE Aviation case study](https://www.autodesk.com/autodesk-university/class/Taking-Generative-Design-Next-Level-LARGE-Jet-Engine-Component-2022)) 

Porsche also used generative design and PBF to create a 3D-printed housing for an electric drive intended for small-series production. Engineers used generative design to integrate several components, including bearings, heat exchangers, and the oil supply system, into a more compact structure. The product was manufactured using laser metal fusion (LMF), a powder bed fusion process in which a laser selectively melts layers of aluminum alloy powder. By integrating multiple functions into a single housing and incorporating lightweight lattice structures, Porsche reduced housing component weight by about 40% while doubling stiffness in highly stressed areas. The integration also eliminated about 40 assembly steps, cutting production time by about 20 minutes. This product demonstrates how generative design and PBF can work together to consolidate components, improve structural performance, and reduce manufacturing complexity. ([Porsche – Electric Drive Housing from a 3D Printer](https://newsroom.porsche.com/en/2020/innovation/porsche-protoype-small-production-electric-drive-housing-3d-printer-23235.html)).


## Process

The pliers are made up of three components, two pliers and a spring component. The two pliers are printed using PLA. This creates accurate, rigid, and detailed components that are able to securely pick up various small objects. These two components are joined together through a keyed slip-joint pivot. One plier has an extrusion with a flattened pin on the top. The other plier has a circular cut with two small extrusions on the side, which allow the other plier to slot in and stay on. This allows the two pliers to move around the pivot while still keeping them connected.

The third component is the spring. This component is made from TPU because of its flexible properties. The component has two dovetails on either end to allow it to slot into the two pliers. The material forms a ninety-degree angle, which allows the spring to flex when the pliers are squeezed and return the pliers to their original position when released.

Throughout the design process, I had to consider the dimensions of the pivot, the clearances between the two pliers, and the dimensions of the spring. The components needed to be close enough together to stay connected while still having enough clearance to move freely after printing. I also had to make sure the spring was flexible enough to allow the pliers to open and close without being too weak.

## CAD Model

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH90d2dQT28d5b602811c00167e441a890c9?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>

## Print Settings

| Pliers                     | 
| ---------------------------| 
| Material - PLA             |
| Nozzle - 0.6 mm            |
| Sparse Infill - Gyroid 15% |
| Top Infill - Monotonic     |
| Perimeters - 3             |

| Spring Component           | 
| ---------------------------| 
| Material - TPU (95A)       |
| Nozzle - 0.6 mm            |
| Sparse Infill - Gyroid 25% |
| Top Infill - Monotonic     |
| Perimeters - 2             |


## Plier Specifications

Jaw Length - 20mm

Jaw Capacity 30mm

## Gallery

{% include gallery caption="Pliers Gallery" %}

[Pliers in motion](https://youtube.com/shorts/6TB6SfcN4T0)



