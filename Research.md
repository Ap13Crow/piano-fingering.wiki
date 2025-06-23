# 1 Research Problem {#research-problem .unnumbered}

Piano fingering---the assignment of the ten fingers to successive
notes---has a direct impact on phrasing, speed, and injury prevention,
yet remains largely manual and subjective. Existing automatic methods
either (i) oversimplify hand biomechanics or (ii) require pre-annotated
datasets that are costly to obtain. The proposed research asks:

> *Can a constraint-satisfaction search algorithm, fed by automatically
> extracted MusicXML from score images, generate pianistically ergonomic
> fingerings that outperform current rule-based and data-driven
> baselines on accuracy and playability?*

Key constraints include finger identity (thumb = 1 ... pinky = 5 per
hand), physical span ($\leq$ one octave per hand at any moment), and
minimal lateral hand motion across passages. Solving this as a
systematic search/CSP bridges two course themes---constraint reasoning
and heuristic search---with a real-world music-AI application.

# 2 Related Work {#related-work .unnumbered}

::: center
  **Approach**                         **Representative study**                                                                    **Insight for this project**
  ------------------------------------ ------------------------------------------------------------------------------------------- ------------------------------------------------------------------
  **Partial CSP / heuristic search**   Variable-neighbourhood search shows CSP framing is tractable and tunable [@herremans2015]   Confirms fitness-function design and neighbourhood moves matter.
  **Probabilistic sequence models**    Merged-output HMM for both hands [@nakamura2014]                                            Highlights need for left--right hand coordination constraints.
  **Dynamic programming rules**        Simple DP for polyphonic fingering [@kasimi2007]                                            Demonstrates state-space pruning via biomechanical rules.
  **Neural approaches**                BI-LSTM fingering estimator [@chen2023], CRF model [@randolph2023]                          Provide benchmarks; their data hunger motivates symbolic search.
  **Reinforcement learning**           Model-based RL to optimise fingerings [@wang2023]                                           Suggests reward shaping aligned with ergonomic cost.
  **Pitch-difference heuristics**      PdF model for playability [@zhang2022]                                                      Offers an alternative distance-cost term to embed in CSP.
  **Open-source tools**                *pianoplayer* Python package [@pianoplayer]                                                 Serves as a lightweight baseline to compare against.
:::

These works collectively show that no single method yet unifies CSP
rigour with affordable data pipelines from printed scores.

# 3 Research Goal & Methodology {#research-goal-methodology .unnumbered}

## 3.1 Objectives {#objectives .unnumbered}

1.  **End-to-end prototype**: PDF $\rightarrow$ MusicXML $\rightarrow$
    CSP $\rightarrow$ fingered score.

2.  **Algorithmic novelty**: Adaptive heuristic-guided backtracking that
    tunes penalties for lateral hand motion during search.

3.  **Empirical evaluation**: Quantify finger-transition cost, hand-span
    violations, and subjective "ease" ratings from expert pianists.

## 3.2 Data & Tools {#data-tools .unnumbered}

::: center
  **Component**               **Tool / Library**                                                                      **Rationale**
  --------------------------- --------------------------------------------------------------------------------------- -------------------------------------------------------
  Optical Music Recognition   **Audiveris 5.3** [@audiveris]                                                          Converts PDF scores to MusicXML with CLI integration.
  Symbolic music parsing      **music21** fingering/articulation modules [@music21]                                   Provides Python objects for notes, hands, and spans.
  Search / CSP engine         Custom Python using `python-constraint` + heuristics inspired by VNS [@herremans2015]   Allows adaptive parameter tuning of branching order.
  Baselines                   `pianoplayer` (rule-based) [@pianoplayer]; BI-LSTM model [@chen2023]                    Enable comparative study.
:::

## 3.3 Algorithm Design {#algorithm-design .unnumbered}

1.  **State**: Tuple
    $\langle\text{note-index}, \text{left-finger}, \text{right-finger}, \text{hand-position}\rangle$

2.  **Constraints** (hard):

    -   One finger per simultaneous note

    -   Hand span $\leq$ 12 semitones

    -   No finger reuse within a chord

3.  **Cost function** (soft, summed):

    -   Finger-stretch penalty $\propto$ interval from thumb

    -   Lateral-motion penalty $\propto$ Euclidean distance of hand
        centres [@pluntke2007]

    -   Finger-substitution penalty from PdF studies [@zhang2022]

4.  **Search**:

    -   Initial solution via greedy nearest-neighbour

    -   Iterative deepening A$^*$ with adaptive weight on motion penalty
        (self-adaptation concept [@cotta2005])

    -   Early termination if solution cost \< expert-defined threshold

## 3.4 Evaluation Plan {#evaluation-plan .unnumbered}

::: center
  -------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Metric**           **How measured**
  **Accuracy**         \% agreement with authoritative editions on five test pieces (Bach Invention No. 8, Chopin Op 10 No 3, Debussy "Clair de lune", Beethoven Op 27 No 2 I, Ravel Pavane).
  **Ergonomic cost**   Average per-note cost described above; should be lower than baselines.
  **Expert rating**    Blind evaluation by $\geq$ 3 pianists on 5-point Likert ease scale.
  **Runtime**          Mean CPU seconds per 1 000 notes (targets \< 30 s on i7-laptop).
  -------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

# 4 Expected Contributions {#expected-contributions .unnumbered}

-   **Technical**: A reproducible Python toolkit that converts any score
    PDF into an ergonomically fingered MusicXML stream

-   **Scientific**: Evidence that constraint-guided search can rival or
    surpass data-hungry neural models for piano fingering

-   **Pedagogical**: A new dataset of expert-annotated fingerings for
    five canonical works, released under CC BY-SA

# 5 References {#references .unnumbered}

::: thebibliography
9 Herremans, D. & Sorber, D. "A Variable Neighbourhood Search Algorithm
to Generate Piano Fingerings." *International Transactions in
Operational Research*, 2015.
<https://dorienherremans.com/sites/default/files/ITOR_VNS_APF_preprint.pdf>

Nakamura, E. et al. "Merged-Output HMM for Piano Fingering of Both
Hands." *ISMIR 2014*.
<https://archives.ismir.net/ismir2014/paper/000251.pdf>

Kasimi, A. "A Simple Algorithm for Automatic Generation of Polyphonic
Piano Fingerings." *ISMIR 2007*.
<https://archives.ismir.net/ismir2007/paper/000355.pdf>

Chen, J. et al. "Automatic Piano Fingering Estimation Using BI-LSTM
Networks." *ACM MM*, 2023.
<https://www.researchgate.net/publication/367271499_AUTOMATIC_PIANO_FINGERINGS_ESTIMATION_USING_RECURRENT_NEURAL_NETWORKS>

Randolph, D. A. et al. "Modeling Piano Fingering Decisions with
Conditional Random Fields." UIC Tech Report, 2023.
<https://nlp.lab.uic.edu/wp-content/uploads/sites/314/2023/06/Randolph_CRF2.pdf>

Wang, H. et al. "Generating Piano Fingering with Model-Based
Reinforcement Learning." *Applied Sciences*, 2023.
<https://www.mdpi.com/2076-3417/13/20/11321>

Zhang, L. "Estimation of Playable Piano Fingering by Pitch-Difference
Matching." *EURASIP J. ASMP*, 2022.
<https://asmp-eurasipjournals.springeropen.com/articles/10.1186/s13636-022-00237-8>

PianoPlayer. *GitHub Repository*, 2025.
<https://github.com/marcomusy/pianoplayer>

Audiveris Project. *Audiveris v5.3 Handbook*, 2025.
<https://audiveris.github.io/audiveris/_pages/handbook/>

Cuthbert, M. S. A. *music21* Documentation, 2025.
<https://www.music21.org/music21docs/moduleReference/moduleArticulations.html>

Pluntke, F. "Constraint-Based Score Annotation." *Constraints*, 2007.
<https://link.springer.com/article/10.1007/s10601-007-9015-y>

Cotta, C. "Self-Adaptive Parameters in Genetic Algorithms." *Journal of
Heuristics*, 2005.
<https://www.researchgate.net/publication/221418906_Self-adaptive_parameters_in_genetic_algorithms>
:::
