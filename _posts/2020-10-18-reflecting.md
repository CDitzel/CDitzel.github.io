---
title: ""
description: "Reflecting Objects: Which objects in the scene explain the radio frequency spectrum?"
seo_description: >-
  Self-supervised radar–camera correspondence learning: trained on synchronized
  but unlabelled radar and camera data, a network learns which image regions
  the radar reflections come from.
background: /assets/img/web/refobjs-banner.jpg
thumbnail: /assets/img/web/refobjs-card.jpg
author: [Carsten Ditzel]
categories: [Self-supervised Learning, Sensor Fusion]
---

{: .lead}
Which objects in a camera image are responsible for what the radar sees? In
this project from my doctoral research at Ulm University, a neural network
learns to answer that question by itself. It is trained on synchronized radar
and camera recordings without a single manual label, and it marks the image
regions that the radar reflections come from.

<div class="highlights row">
  <div class="col-md-4">
    <div class="highlight">
      <i class="fa fa-tags" aria-hidden="true"></i>
      <h3>No labels</h3>
      <p>Camera and radar supervise each other, so no manual annotation is needed.</p>
    </div>
  </div>
  <div class="col-md-4">
    <div class="highlight">
      <i class="fa fa-signal" aria-hidden="true"></i>
      <h3>Low-level radar</h3>
      <p>The network sees range, angle and velocity maps, not a list of detected targets.</p>
    </div>
  </div>
  <div class="col-md-4">
    <div class="highlight">
      <i class="fa fa-crosshairs" aria-hidden="true"></i>
      <h3>Localization</h3>
      <p>A heatmap shows where in the image the radar reflections originate.</p>
    </div>
  </div>
</div>

## Why radar

Radar keeps working where cameras and lidar struggle. In fog, rain, snow,
darkness or glare it still provides reliable estimates of the obstacles in its
field of view, which makes it an invaluable sensor for autonomous vehicles. Its
measurements are much harder to read than a camera image, though: they show
reflected energy over range and angle rather than recognizable objects.

<figure class="figure">
  <img src="{{ '/assets/img/web/refobjs-fog.webp' | relative_url }}" class="figure-img img-fluid"
       width="1594" height="1047" loading="lazy"
       alt="Bird's-eye radar view with bright reflections next to a grey, foggy camera image of a road with a green triangle outlining the radar's field of view">
  <figcaption class="figure-caption">
    Radar (left, bird's-eye view) and camera (right) in dense fog. The radar
    still picks up strong reflections; the green outline marks its field of view
    in the camera image.
  </figcaption>
</figure>

## Learning without labels

Labelled data is scarce. Producing it means trained people marking objects in
hours of sensor recordings, which costs more time and money than most companies
and research groups can spend. Annotators inevitably make mistakes, and their
choice of what to label brings human bias into the training: it steers the
algorithm in a certain direction from the start and keeps it from discovering
patterns of its own.

<figure class="figure">
  <img src="{{ '/assets/img/web/refobjs-annotation.webp' | relative_url }}" class="figure-img img-fluid"
       width="1182" height="504" loading="lazy"
       alt="A camera image with a hand-drawn 3D box around a parked car, and the same box in a 3D point cloud, connected by arrows labelled approximation and adjustment">
  <figcaption class="figure-caption">
    Annotating objects by hand: a box drawn in the 2D camera image lacks depth
    and has to be refined manually against the 3D point cloud.
  </figcaption>
</figure>

A more natural approach lets the network find interesting properties and
correlations in the data by itself, without predefined targets.

## Staying close to the sensor

High-level inputs such as detected targets or object lists have another
drawback. Every processing step along the sensor chain can alter or discard
information that would have been valuable later on. In terms of [information
theory](https://en.wikipedia.org/wiki/Information_theory), the part of its input
that a step loses is the equivocation, and nothing further downstream can
recover it. The only way to avoid it is to capture the data as close to the
sensor as possible.

<figure class="figure">
  <img src="{{ '/assets/img/web/refobjs-information.svg' | relative_url }}" class="figure-img img-fluid"
       width="940" height="355" loading="lazy"
       alt="Information flow diagram: the input entropy H(x) and output entropy H(y) overlap in the mutual information I(x,y); equivocation H(x|y) leaves the channel, irrelevance H(y|x) enters it">
  <figcaption class="figure-caption">
    Information flow through a processing step. The equivocation
    <i>H(x|y)</i> is the part of the input that never reaches the output; the
    irrelevance <i>H(y|x)</i> is what the step adds.
  </figcaption>
</figure>

The radar data therefore go through only minimal preprocessing. The network
receives range–azimuth and range–velocity maps computed from the raw signal,
which keep far more of the measurement than a handful of detected points.

<figure class="figure">
  <img src="{{ '/assets/img/web/data_repr.webp' | relative_url }}" class="figure-img img-fluid"
       width="800" height="386" loading="lazy"
       alt="Animated range-azimuth and range-velocity radar maps and a 3D range-azimuth-velocity point cloud, next to a camera video of people walking">
  <figcaption class="figure-caption">
    What the network gets to see: range–azimuth and range–velocity maps and the
    full range–azimuth–velocity cube of the radar, next to the synchronized
    camera image.
  </figcaption>
</figure>

## Crossmodal correspondence learning

The training task comes from the data itself. Radar and camera record the same
scene at the same time, so each modality can supervise the other. The network
is shown pairs of camera and radar frames, some recorded at the same moment and
some not, and has to tell which is which. To solve this auxiliary task it has
to learn what the two sensors have in common.

Two separate encoders turn the camera image and the radar map into embeddings.
Matching pairs are pulled closer together in the embedding space, mismatched
pairs are pushed apart. The network thereby learns semantically meaningful
representations of one and the same real-world scene, captured by two
physically very different measurement principles.

<figure class="figure">
  <img src="{{ '/assets/img/web/architecture.webp' | relative_url }}" class="figure-img img-fluid"
       width="1200" height="630" loading="lazy"
       alt="Network diagram with a camera encoder on top and a radar encoder below, merging into a correspondence score and an upscaled localization map">
  <figcaption class="figure-caption">
    The camera encoder (top) keeps a spatial grid of features, the radar
    encoder (bottom) compresses the radar map into a single vector. Comparing
    that vector with every grid cell decides whether the pair matches; the
    resulting map, upscaled to the image, shows where the match comes from.
  </figcaption>
</figure>

## Results

To tell matching from mismatched pairs, the network has to find the parts of
the image that explain the radar signal. Its correspondence map therefore
highlights the objects that reflect the radar waves. In the outdoor test scenes
these are mostly the people walking in front of the sensors, while the
background stays largely dark.

<figure class="figure">
  <img src="{{ '/assets/img/web/refobjs-heatmaps.webp' | relative_url }}" class="figure-img img-fluid"
       width="1280" height="961" loading="lazy"
       alt="Grid of 25 camera images of people walking on a campus path, with red heatmaps over the people">
  <figcaption class="figure-caption">
    Correspondence maps on outdoor test scenes: red marks the image regions the
    network associates with the radar signal.
  </figcaption>
</figure>

<figure class="figure">
  <div class="row">
    <div class="col-sm-6">
      <img src="{{ '/assets/img/web/res1.webp' | relative_url }}" class="figure-img img-fluid"
           width="600" height="425" loading="lazy"
           alt="Animation: a red heatmap follows a person walking towards the sensors at dusk">
    </div>
    <div class="col-sm-6">
      <img src="{{ '/assets/img/web/res2.webp' | relative_url }}" class="figure-img img-fluid"
           width="600" height="425" loading="lazy"
           alt="Animation: red heatmaps follow several people walking along a path at dusk">
    </div>
  </div>
  <figcaption class="figure-caption">
    Over time, the highlighted regions follow the people moving through the
    scene.
  </figcaption>
</figure>

The correspondence between the two sensors can then serve safety-relevant
applications further downstream. The follow-up project, GenRadar, goes one step
further and generates complete camera images from radar data alone.

<p class="text-center">
  <a class="btn btn-outline-primary" href="{{ '/GenRadar/' | relative_url }}">
    Continue with GenRadar <i class="fa fa-arrow-right" aria-hidden="true"></i>
  </a>
</p>
