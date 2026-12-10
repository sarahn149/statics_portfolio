---
layout: project
title: statics portfolio 
description: designing a statically sound truss
technologies:
  - google sheets
featured: false   # change to true to always show this project on your home page
image: /assets/images/warren.png
imagealt: Warren truss pedestrian bridge design
---

## Summary and Deign Goals

The goal of this project was to design a lightweight pedestrian bridge that satisfies the supportable load, factor of safety, and deflection requirements. A Warren truss design was chosen because of its simple geometry, triangular arrangement, and efficient distribution of loads.

The design requirements were:

- Bridge span: 12 m
- Bridge width: 2 m
- Truss height: 2-3 m
- Maximum pedestrian load: 30 kN
- Minimum factor of safety: 2.0
- Maximum vertical deflection: 25 mm

## Truss Geometry and Design

The bridge is made up of two identical Warren trusses. Each truss has 9 joints and 15 members. All of the members are 3 meters long, and the truss has a height of 2.598 m. The diagonal members make an angle of 60 degrees. All the members are hollow circular structural steel tubes.

A pin support and a roller support were used and can be seen in the boundary conditions.

## Engineering Analysis

The pedestrian load is distributed symmetrically between the two trusses. The method of joints was used to calculate member forces and the self-weight of the structure was taken into account. Axial stress, factors of safety for yielding and buckling were also calculated. Additionally the unit load method was used to find vertical deflection. Google sheets waas used to automate the calculations and compare designs.

## Design Comparison

| Property | Initial Design | Final Design |
| --- | --- | --- |
| Outer diameter (mm) | 60 | 60 |
| Wall thickness (mm) | 3 | 2 |
| Total truss mass (kg) | 380.024 | 257.794 |
| Minimum yield FOS | 13.743 | 9.677 |
| Minimum buckling FOS | 4.910 | 3.574 |
| Deflection (mm) | 1.658 | 2.353 |

## Conculsion

Reducing the wall thickness from 3 mm down to 2 mm reduced the overall truss mass by 32.2%. The final design still statisfies the strength, buckling, and deflection requirements with the same loading conditions.

## Supporting Calculations and Drawings

[View handwritten calculations and truss drawings (PDF)]({{ site.baseurl }}/assets/StaticsPortfolioNotebook.pdf)

## Spreadsheet Analysis

[View Google Sheets calulations](https://docs.google.com/spreadsheets/d/1DtVzLgF7KTB9WinZ6_xQriQyjsWWv_DssJGZ0HJnmPE/edit?usp=sharing)

