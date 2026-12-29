---
# Documentation: https://wowchemy.com/docs/managing-content/

title: Inferring the Geometry of Convex Shapes from Their Gauss Digitization
subtitle: ''
summary: ''
authors:
- admin
- David Coeurjolly
- Tristan Roussillon
tags: [ "geometric inference", "Gauss digitization", "convex hull geometry", "digital normal estimation", "digital geometry", "nD" ]
categories: []
date: '2026-11-11'
lastmod: 2026-11-11T17:39:45+01:00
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
publishDate: '2026-11-11T16:39:45.518558Z'
publication_types:
- '2'

abstract: 'This paper studies how well we can infer the geometry of a (smooth or not) convex shape $X$ from the convex hull $Y_h$ of its Gauss digitization with a given gridstep $h$. Without smoothness constraint on $X$, we first present results concerning the proximity of facet normal vectors to the shape normal vectors, as well as a relation between the number of lattice points just above a facet and its area. Then, further results can be obtained when $X$ is smooth, that are valid in arbitrary dimension $d$. More precisely, we show that the boundary of $Y_h$ is Hausdorff-close to the boundary of $X$ with distance less than $\sqrt{dh}$, and that the vertices of $Y_h$ are even much closer (some $O(h^\frac{2d}{d+1})$). Our main result states that the geometric normal vectors to the facets of $Y_h$ tend to the smooth shape normals with a speed $O(\sqrt{h})$, and the bound is tight. Finally we compare experimentally the performances of several normal estimators built upon the normal vectors to the facets of $Y_h$ with state-of-the-art estimators. We also perform statistical analyses over the facets of digitized convex hulls, like their area, diameter or width as a function of the digitization gridstep. Both our new theoretical properties and our numerical experiments confirm that the convex hull of a digitized shape provide relevant information on the geometry of the underlying Euclidean convex shape, and can be used to construct fast and accurate geometric estimators.'


publication: '*J. Math. Imaging Vis.*, 68(3): 25, 2026'
doi: 10.1007/S10851-026-01309-6
links:
- name: URL
  url: https://doi.org/10.1007/s10851-026-01309-6
---
