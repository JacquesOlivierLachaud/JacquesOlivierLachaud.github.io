---
# Documentation: https://wowchemy.com/docs/managing-content/

title: Fast and Exact Convex and Concave Decomposition of Digitized Shapes
subtitle: ''
summary: ''
authors:
- admin
- Tristan Roussillon
tags: [ "surface approximation", "digital geometry", "digital convexity", "3D" ]
categories: []
date: '2026-10-11'
lastmod: 2026-10-11T17:39:45+01:00
featured: true
draft: false
url_code: 

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
# Focal points: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight.
image:
  caption: ''
  focal_point: ''
  preview_only: false

# Projects (optional).
#   Associate this post with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `projects = ["internal-project"]` references `content/project/deep-learning/index.md`.
#   Otherwise, set `projects = []`.
projects: [ "stable-proxies" ]
publishDate: '2026-10-11T16:39:45.518558Z'
publication_types:
- '2'

abstract: 'In this paper, we consider the geometrical analysis of oriented digital surfaces, which form the boundary of connected voxel sets. We present a fast and exact method for the detection and reconstruction of its convex and concave parts. The main ingredient is the notion of visibility, which joins some pairs of points whenever the straight segment between them stays sufficiently close to the input surface without crossing it. It entails a definition of local convexity/concavity. Then, outer and inner candidate segments are assembled separately into visible facets, thus building polyhedral approximations of the local convex and concave zones. Furthermore we propose two different optimizations: the first one is a probing-based method to accelerate the detection of locally convex and concave vertices and the other is a top-down hierarchical filtering approach to reduce the number of visibility tests. Combined together, they induce considerable speed-up and enable the processing of large 3D images.'


publication: '*J. Math. Imaging Vis.*, 68(4): 40, 2026'
doi: 10.1007/S10851-026-01314-9
links:
- name: URL
  url: https://doi.org/10.1007/s10851-026-01314-9
---
