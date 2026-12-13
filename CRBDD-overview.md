---
title: Overview of CRBDD, the Coconut Rhinoceros Beetle Damage Detection Project
author: Aubrey Moore
date: 2026-10-25
updated: 2026-10-26
---

This blog post provides preliminary software documentation for CRBDD, the Coconut Rhinoceros Beetle Damage Detection Project.

## Background

The objective of CRBDD is to provide a standardized automated system for detecting coconut palms in digital images and for measuring the extent of coconut rhinoceros beetle (CRB), *Oryctes rhinoceros*, feeding damage to each detected palm.


Feeding damage is caused by CRB adults which bore into crowns to feed on sap. CRB grubs feed only on decaying plant material and do no damage. 
CRB adults are not true defoliators. Damage is caused to developing fronds inside the crown as the beetle bores through them on its way to the center of the crown to feed on sap.
The beetle feeds in the bore hole for only a few days and then leaves the tree.
When damaged fronds emerge from the crown and expand, several weeks later, distinctive v-shaped cuts become apparent and can be seen over a distance of several hundred meters.
V-shaped cuts remain visible until the frond senesces and falls off the palm after about 12 months.

Visual surveys of CRB damage have long been used for early detection of CRB in new geographic areas and to monitor changes over time and space, especially in response to control activities,
Prior to the advent of digital photography and geographic positioning systems, surveys were done by direct observation. These days, survey data are usually collected as georeferenced images.
In addition to planned surveys, many images available on the internet contain occurrences of healthy, damaged and dead coconut palms. 
Images containing coconut palms are uploaded to the World Wide Web at an estimated rate of 58 to 1,400 images per second (roughly 5 million to 120 million per day) (Google AI, 2026-12-13).

Much of the information in this blog post is available in [this screencast](https://doi.org/10.5281/zenodo.22984117).

## CRBDD Design Features

```{figure} images/images_for_crbdd/system_diagram1.svg
:label: crbdd_system_diagram
:align: left
System diagram.
```


* FOSS, See [](#crbdd_system_diagram).
* Python
* SAM3
* Spatialite database
* QGIS
* This blog article and future documentation will be written using [Myst markdown](https://mystmd.org/). 

## Details for Key Features

### Segment Anything Model (SAM3)

### SpatiaLite Database

See [](#my-mermaid-figure).

```{figure}
:label: my-mermaid-figure
:align: left
My nice figure.
```{mermaid}
erDiagram

    image {
        integer image_id PK "AUTOINCREMENT"
        text image_path "UNIQUE"
        integer image_width
        integer image_height
        text timestamp
        real meters_from_previous_location
        geometry location "POINT"
    }

    tree {
        integer tree_id PK "AUTOINCREMENT"
        integer image_id FK
        integer class_id
        real confidence
        integer tree_touches_edge "DEFAULT 0"
        integer shape_class
        integer soft_tree_class
        real soft_tree_prob
        text tree_class
        geometry tree_poly "POLYGON"
        real pixel_count "GENERATED ALWAYS AS (ST_Area(tree_poly)) VIRTUAL"
    }

    cut {
        integer cut_id PK "AUTOINCREMENT" 
        integer tree_id FK
        geometry cut_poly "POLYGON"
    }

    image ||--o{ tree : "contains"
    tree ||--o{ cut : "contains"
```



### SVG Images

## Workflow

### Inputs

Info coming soon.

### Differentiating Between Live and Dead Trees

Live and dead coconut palms can be differentiated using the shape of objects detected by SAM3 which are stored in the database as a polygon in the **tree_poly** field of the **tree** table.

Each shape is encoded as a set of seven invariant feature values derived from image central moments (Hu moments). 
These moments are invariant to translation (position), scale (size), and rotation (orientation).

A random forest classification (RFC) model was trained to differentiate between live and dead trees. RFC was chosen because it outperformed 
Gradient Boosting, KNN, SVN+M and Logistic Regression models for this application (see /home/aubrey/Desktop/crb-2026-05-13/sklearn_classifier_comparison.ipynb).

**RFC model training.**

```{figure}
:label: my-mermaid-figure2
:align: left
My nice figure.
```{mermaid}

flowchart TD
    a[SAM3 segmentation model for <b>coconut palm trees</b>] -->
    A["tree shapes (tree_polys)"] --> B["shape descriptors (log Hu invariants)"]
    B --> C[Random Forest classification model]
    C --> D[tree classified as live or dead] --> E[save tree_class in tree table]
```

### Detecting V-shaped Cuts

Cuts to tree polygons are detected using elliptic Fourier analysis (EFA) [details](asking-gemini-to-find-vcuts).
Resulting cut shapes are classified in the same way that tree shapes were: Hu moments invariants are used for feature extraction and HDBSCAN is used for for clustering and discrimination.

### Outputs

### Results

The gold standard for a CRB occurrence records is specimens identified by a qualified taxonomist and confirmation by DNA barcoding.
However, suspected CRB feeding damage detected in images may provide evidence of occurrence. Note that if a v-shaped cut was caused by an a CRB adult,
there will always be an associated bore hole. If a bore hole is not be visible from the ground, it may be necessary to fell the coconut palm and dissect the crown to confirm presence of a bore hole caused by adult CRB feeding.
