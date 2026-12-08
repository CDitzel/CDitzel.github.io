---
title: ""
description: "Contact constraint enforcement at large deformations using a consistent augmented Lagrangian formulation and Mortar-type discretization"
seo_description: >-
  Master's thesis on frictional contact at finite deformations: an augmented
  Lagrangian method with nonlinear complementarity functions, combined with a
  Mortar discretization.
background: /assets/img/web/contact-banner.jpg
thumbnail: /assets/img/web/contact-card.jpg
author: [Carsten Ditzel]
categories: [Finite Element Method, Contact Mechanics]
---

My master's thesis at the [Institute of Mechanics and Computational Mechanics
(IBNM)](https://www.ibnm.uni-hannover.de) of Leibniz Universität Hannover dealt
with the numerical simulation of contact between deformable bodies. The poster
below summarizes the method and its results.

## Abstract

The robust and stable solution of contact problems at finite deformations,
especially with friction, remains a major challenge in computational mechanics.
In addition to material and geometric nonlinearities, the contact conditions
themselves are strongly nonlinear and non-smooth, and common approaches such as
penalty methods compromise either the algorithmic performance or the physical
accuracy of the results.

This thesis enforces the normal and frictional contact constraints with a
consistent augmented Lagrangian formulation. The complementarity conditions,
which describe the admissible domain and the contact states, lead to an
optimization problem with non-differentiable inequality constraints. They are
recast as nonlinear complementarity functions, which are non-smooth but
continuous and cover every contact state (separation, stick and slip) within
their solution branches. All nonlinearities, including the search for the
active contact set, are therefore resolved within one global iteration loop,
while the size of the global system stays constant. The method is combined with
a Mortar discretization based on nodally averaged quantities, which gives a
variationally consistent interface coupling and smoother transitions between
contact states.

Numerical examples with a highly deformed master surface and with frictional
sliding along a tilted surface with partial loss of contact show good
computation times and reliable contact detection. Compared with penalty
regularizations, the scheme is faster and more robust under frequent changes of
the active set, as it avoids cycling between contact states, although each
change temporarily slows convergence. Its drawbacks are a worse condition number,
because the formulation also produces equilibrium contributions from distant
points, and asymmetric tangent matrices, caused by the Mortar coupling and by
large frictional sliding, which require dedicated solution techniques.

## Poster

{% assign poster_pdf = '/assets/img/contact_poster_ditzel.pdf' | relative_url %}
<figure class="figure poster">
  <object class="poster-embed" data="{{ poster_pdf }}#view=FitH&amp;navpanes=0&amp;pagemode=none" type="application/pdf"
          aria-label="Master's thesis poster (PDF)">
    <a href="{{ poster_pdf }}">
      <img src="{{ '/assets/img/web/contact-poster.jpg' | relative_url }}" class="img-fluid"
           alt="Master's thesis poster with sections on the field of research, methods, results and outlook">
    </a>
  </object>
  <figcaption class="figure-caption">
    Master's thesis poster, Leibniz Universität Hannover.
    <a href="{{ poster_pdf }}">Download the PDF</a>
  </figcaption>
</figure>
