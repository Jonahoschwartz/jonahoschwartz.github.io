---
layout: post
title: Ligand Context is <s>All</s> Some of What You Need
date: 2026-12-29
description: Improving conformational biasing
tags: allostery protein-design inverse-folding
giscus_comments: false
related_posts: false
---

One paper I enjoyed this year is Cavanagh et al.'s [Computational design of conformation-biasing mutations to alter protein functions](https://doi.org/10.1126/science.adv7953). In this they compare the ProteinMPNN scores of a protein in two conformations, and mutations that score much higher in one versus the other are likely to lock a protein into that conformation. It's kind of so simple as to be almost obvious, but they really captured how useful the method can be. Gives hope to those of us who are not 10x machine learning engineers that clever uses of tools can have as high of an impact as inventing a new one with +1% performance.

{% include figure.liquid loading="eager" path="assets/img/blog/cb-workflow.png" class="img-fluid" alt="Three-panel figure. A: a protein switching between two conformations. B: bar charts of conformational occupancy for wild type and for conformation-biased and neutral mutants. C: the workflow, in which every point mutant is paired with each backbone, scored by an inverse folding model, and the two scores plotted against each other so that off-diagonal mutants are the conformation-biasing predictions." %}

<div class="caption">
  The method in one figure. From Cavanagh et al., <em>Computational design of conformation-biasing mutations to alter protein functions</em>, <a href="https://doi.org/10.1101/2025.05.03.652001">bioRxiv 2025.05.03.652001</a>; published version in <a href="https://doi.org/10.1126/science.adv7953">Science 391, eadv7953 (2026)</a>.
</div>

In my mind there are sort of two forms of allosteric mutation, one that stabilizes a particular conformation so as to prevent switching and one that prevents strain propagation through a protein (probably more elegantly and correctly described in [Core physical principles of allostery](https://doi.org/10.1016/j.bpj.2026.09.031) by Rouviere, Rivoire and Ranganathan). This clever method takes advantage of the first form, but I think it lacks the resolution or dynamics for the second. I've found the method works relatively well, even with AF3 predicted structures: it does not pull out ALL the allosteric hotspots but some, for a lot of things that's all you need.

However, one challenge is that conformational switching is often a result of ligand binding. Their current method does not capture that residue bias, as the inverse folding methods they employ are agnostic to non-protein components (likely more due to when the paper was written than an omission by the authors). So proteins whose conformational shifts are triggered by binding of a non-protein ligand may be poorly served by this method.

I compared the method using the transcription factor CadC, which binds cadmium using 4 coordinating cysteines (positions 7, 11, 58, 60). Obviously, if you mutate those, the protein would be locked in the DNA bound form. However conformational biasing with ProteinMPNN basically ignores these positions.

{% include figure.liquid loading="eager" path="assets/img/blog/cadc-proteinmpnn-bias.png" class="img-fluid" alt="Heatmap of ProteinMPNN bias for CadC. Each column is a position and each row a mutant amino acid. The cysteines at 7, 11, 58 and 60 show no strong signal." %}

<div class="caption">
  Blue is biased toward the DNA bound form, which can mean an inability to bind cadmium.
</div>

However! We use LigandMPNN and BAM! The four cysteines are clear as day! Well... not all of them. 11 is not called out, and 58 only weakly. Interestingly in my internal data on this protein those positions don't actually matter as much as 7 and 60, which have strong blue lines.

{% include figure.liquid path="assets/img/blog/cadc-ligandmpnn-bias.png" class="img-fluid" alt="The same heatmap computed with LigandMPNN. Strong blue columns now appear at the cadmium-coordinating cysteines, and at position 95." %}

<div class="caption">
  The same comparison with LigandMPNN, which does see the cadmium.
</div>

It also pulls out position 95, which my data has shown abolishes the ligand bound conformation. Even specific charged mutations at 98, which in my data bias toward the DNA bound conformation, are captured, which I chalk up to tighter binding to the DNA backbone. I don't see the effect for 41 and 81, so experiments are still important, but I would call this an improvement, so in the future I will be using this tool with a ligand-aware inverse folding model.
