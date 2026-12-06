---
title: mecA and vanA - We Say These Words All The Time, But What Do They Actually Do?
author: Ken Koon Wong
date: '2026-12-05'
slug: mec-van
categories:
- mrsa
- meca
- vana
- amr
- cell wall
tags:
- mrsa
- meca
- vana
- amr
- cell wall
excerpt: "Everyday is a school day: what mecA and vanA actually make, why PBP2a can't work alone, and how one atom costs vancomycin 1000-fold. 🧐"
---

> Everyday is a school day: what mecA and vanA actually make, why PBP2a can't work alone, and how one atom costs vancomycin 1000-fold. 🧐

## Motivations
We've always heard about these genes, but clinically we look at the susceptibility and don't pay too much attention to the mechanism of action of the product of these genes. Since everyday is a school day, let's take a look at these familiar names and get to know them a little bit better than before. Not that `mecA` is related to `vanA` but it's just a coincidence that I lumped them up to learn. Let's explore their sequences, their mechanism of action of resistance, and if we have time, maybe try some molecular dynamic simulation! 

## Objectives:
- [A Quick Refresher - How Do These Antibiotics Even Work?](#how)
- [mecA and PBP2a](#meca)
  - [Why Do Beta-Lactams Bind PBP2a So Poorly?](#pbp2a)
  - [PBP2a Can't Do It Alone](#pbp2)
- [vanA and D-Ala-D-Lac](#vana)
  - [How Can One Atom Cost 1000-Fold?](#one-atom)
  - [Molecular Dynamic Simulation](#mdsim)
- [Opportunities For Improvement](#opportunities)
- [Lessons Learnt](#lessons)

## A Quick Refresher - How Do These Antibiotics Even Work? {#how}
Both type of antibiotics attack the same step of cell wall building, but they grab completely different things.

Peptidoglycan assembly has two steps that matter here. `Transglycosylation` strings the sugar units into long glycan chains. `Transpeptidation` then cross-links the peptide stems hanging off those chains, which is what turns a pile of strands into a mesh strong enough to hold the cell together. The peptide stem ends in a `D-Ala-D-Ala` tail, and the transpeptidase enzyme grabs that tail, chops off the terminal D-Ala, and uses the energy to form the cross-link.

![](https://cdn.rcsb.org/rcsb-pdb/content/6189003b4d77513ca8df7021/pbp-figure1.png)
*direct link from RCSB*

`Beta-lactams` are molecular mimics of D-Ala-D-Ala. They look enough like the real substrate that the transpeptidase active site accepts them, and then the active-site serine attacks the beta-lactam ring and gets stuck — the enzyme is covalently `acylated` and permanently out of commission. The enzymes it does this to are the `penicillin-binding proteins` (PBPs). The key point: **beta-lactams bind the enzyme.**

Let's look at the resemblance of D-ala-D-ala and beta lactams.
![](https://cdn.ncbi.nlm.nih.gov/pmc/blobs/6c2f/4236225/fdc92639a246/nihms640317f1.jpg)
Wow, it's like the same bookends with just different books. 

`Vancomycin` doesn't bind an enzyme at all, it binds the `D-Ala-D-Ala` tail itself. Nothing can get at the stem anymore, so both transglycosylation and transpeptidation cannot occur. The key point: **vancomycin binds the substrate.**

## mecA and PBP2a {#meca}
`mecA` adds one extra enzyme that beta-lactams can barely touch.

`mecA` encodes `PBP2a` (sometimes written PBP2'), an extra penicillin-binding protein that *S. aureus* doesn't normally have. It's carried on a mobile genetic element called `SCCmec` — staphylococcal cassette chromosome *mec* — which integrates into the chromosome.

There is also a regulatory mechanism (reminds me of [AmpC](https://www.kenkoonwong.com/blog/ampc/)) mecA sits next to `mecR1` and `mecI`, a sensor-transducer and a repressor. In theory PBP2a production is inducible only when a beta-lactam is around. In practice these regulatory genes are frequently truncated or deleted in clinical isolates, leaving mecA persistently expressed.

### PBP2a Can't Do It Alone {#pbp2}
Here's the thing I didn't know: PBP2a is a transpeptidase only — its transglycosylase domain is dead, so it can't polymerize glycan strands at all. On its own it'd have nothing to cross-link. What saves MRSA is that beta-lactams mimic D-Ala-D-Ala, a shape only transpeptidase sites recognize, so they never touch the transglycosylase domain of PBP2 — the one native S. aureus PBP that's bifunctional. 

Native PBP2 (take note, not PBP2a) builds the chains, PBP2a (closed active site, barely touched by the drug) cross-links them, and the wall goes up. Which means MRSA's resistance quietly depends on a drug-sensitive native protein to work — feels like that should be exploitable, doesn't it? 🤔

![](pbp2-spin.gif)

This is an animation of the sites of transglycosylation (turqoise) and transpeptidation (orange). They are in fact 2 different sites!!! 

> In MRSA, beta-lactams still disable PBP2's transpeptidase just fine — PBP2a (encoded by mecA) simply does the cross-linking instead.

Additional reading: [Fishovitz et al Penicillin-Binding Protein 2a of Methicillin-Resistant Staphylococcus aureus](https://pmc.ncbi.nlm.nih.gov/articles/PMC4236225/). Good resource, detailed, and yet easy to understand. 

## vanA and D-Ala-D-Lac {#vana}
Now the other one. Vancomycin binds D-Ala-D-Ala, so resistance means making a stem that ends in something else. In `vanA`, D-Ala-**D-Ala** becomes D-Ala-**D-Lactate**.

That's it. That's the change. The terminal alanine's `NH` group becomes an `oxygen` — an ester where there used to be an amide.

Roughly 1000-fold affinity loss, MICs ≥256 µg/mL

![](https://tmedweb.tulane.edu/pharmwiki/lib/exe/fetch.php/vanc_resistance1.png) 

Wow, the above image directly linked to Tulane's which speaks louder than words. Vancomycin caps off the D-ala-d-ala section and there is no subtance for the transpeptidase to cross-link! 

### How Can One Atom Cost 1000-Fold? {#one-atom}
But making D-Ala-D-Lac isn't sufficient on its own: the cell is still producing ordinary D-Ala-D-Ala precursors that vancomycin will bind happily, and a mixed wall is still a losable fight. Hence an operon rather than a gene, doing three jobs — build the new tail (vanA ligase, vanH reductase supplying D-lactate), destroy the old one (vanX dipeptidase, vanY carboxypeptidase), and decide when to bother (vanS/vanR two-component induction, kept off because the parallel pathway is metabolically expensive). 

Unlike mecA's often-broken regulatory genes, vanRS generally works. So vanA is less "a resistance gene" than a small operon that swaps out a biosynthetic pathway and then destroys the evidence of the old one.

Very interesting! so vanA itself is not enough! It needs another mechanism to wipe off all d-ala-d-ala production! Now begs the question, can we do a molecular dynamic simulation to check if vancomycin + d-ala-d-ala vs d-ala-d-lac can confirm the theory? 🤔

### Molecular Dynamic Simulation {#md}
Vancomycin vs its normal target (D-Ala-D-Ala) and the resistant version (D-Ala-D-Lac), which differs by one atom. Three 50 ns runs each.

| | D-Ala-D-Ala | D-Ala-D-Lac |
|---|---|---|
| **Hydrogen bonds held ≥50% of frames** — how many bonds actually grip | 5.3 | 2.3 |
| **Centre-of-mass excursions >0.9 nm** — runs where the drug let go | 0 of 3 | **3 of 3** |
| **Maximum centre-of-mass distance** — furthest it drifted | 0.74 nm | **1.52 nm** |
| **Minimum heavy-atom distance** — closest contact | 0.174 nm | 0.177 nm |
| **MM-PBSA (PB) binding energy** — how tightly it binds | −33.9 | −15.3 kcal/mol |

Vancomycin normally grips its target with about five bonds. The resistant version swaps a single atom, and that drops to two. The drug still binds, but far more loosely: in all three resistant runs it repeatedly peeled away from the target, as far as 1.5 nm, which the normal target never did once. It always came back, and the closest contact distance was the same in both — so this isn't the drug falling off, it's a drug that keeps losing its grip and regaining it. That fits binding roughly 1000× weaker but still real, and it's why vancomycin fails against vanA without the complex ever truly coming apart.

![](VANCO_DADA_vs_VANCO_DALAC_replicas.png)
Wow, there is no complete dissociation! It's just less binding! But probably enough to not be clinically useful, given the mic. Interesting! Is there a ligand that can bind to D-ala-D-lac? 🤔

## Opportunities For Improvement {#opportunities}
- explore whether MRSA's dependence on native PBP2's transglycosylase is possible exploration
- to explore how `mecC` differs from mecA, since I only looked at mecA here

## Lessons learnt {#lessons}
- learnt that beta-lactams bind the *enzyme* while vancomycin binds the *substrate*
- learnt that `PBP2a` is a transpeptidase only, and that MRSA's wall is built by native PBP2 and PBP2a **cooperating** — I had no idea MRSA was dependent on a drug-sensitive native protein 🧐




If you like this article:
- please feel free to send me a [comment or visit my other blogs](https://www.kenkoonwong.com/blog/)
- please feel free to follow me on [BlueSky](https://bsky.app/profile/kenkoonwong.bsky.social), [twitter](https://twitter.com/kenkoonwong/), [GitHub](https://github.com/kenkoonwong/) or [Mastodon](https://rstats.me/@kenkoonwong)
- if you would like collaborate please feel free to [contact me](https://www.kenkoonwong.com/contact/)
