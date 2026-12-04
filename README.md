# Interfacial hydrogen bonding and hydration in lipid bilayers and the boundaries of solute entry rate constants: data and simulation inputs

Manal A. Nael, Laxman M. Alakonda and Khaled M. Elokely

Division of Pharmaceutical Sciences, School of Pharmacy, University of Wyoming, Laramie, Wyoming, United States

Contact: Khaled M. Elokely, kelokely@uwyo.edu

This repository holds the data behind the tables and figures of the article "Interfacial Hydrogen Bonding and Hydration
in Lipid Bilayers and the Boundaries of Solute Entry Rate Constants" and the GROMACS input files of its simulations.
Section numbers (S1-S13) refer to the Supporting Information of the article.

Article: [citation and DOI added at publication]

Archived release: [Zenodo DOI added at release v1.0.0]

## Contents

| Path | What it holds |
|---|---|
| `data/counts` | Entry, exit and leaflet-crossing event counts and source times for each replica, pooled rates, rate ratios with 95% intervals, and the frame-interval change estimates |
| `data/permeability` | Milestoning cells, per-replica counts, water densities and transition counts, permeability contrasts and the ISD comparison |
| `data/profiles` | Umbrella-sampling free-energy profiles, two directions per solute |
| `data/model` | One-dimensional model: member settings, diffusivity profiles, the phase-0 model values and the model-side checks |
| `data/figures` | Every value drawn in Figures 1-7, Figures S1-S12 and the Table of Contents graphic |
| `inputs/production` | Start coordinates, topologies, index files and run parameters of the 18 production runs |
| `inputs/umbrella` | Topologies, index files, start coordinates and run parameters of the umbrella sampling |
| `README.md`, `LICENSE.md`, `CITATION.cff` | This description, the license and the citation record |
| `MANIFEST.sha256` | SHA-256 digest of every other file |

Not deposited, because of their size: the trajectories, the depth series and the starting frames of the umbrella
windows. They are available from the corresponding author on request.

## Systems and run chain

Each production system is a POPC bilayer (496 lipids) with 66 K<sup>+</sup>, 66 Cl<sup>−</sup>, TIP3P water and 91
molecules of one solute: benzene (residue BENZ), phenol (PHEN) or 2-propanol (PRO2). Lipids use CHARMM36, the ions the
CHARMM ion parameters, water CHARMM TIP3P and the solutes CGenFF, run in GROMACS 2025.2 (S1). Each solute has six
independent replicas. The water count differs slightly between replicas because solute insertion removes overlapping
waters, so each replica has its own `topol.top`.

**Force fields.** The production runs use the force-field file of the CHARMM36 (July 2021) GROMACS port
(`inputs/production/*/toppar/forcefield.itp`), which defines every atom type and bonded term but leaves out the port's
pair-correction (NBFIX) table, in place of the trimmed file that CHARMM-GUI writes, so that the solute atom types and
bonded terms are defined (`ffmissingdihedrals.itp` is an empty file that it includes). The umbrella systems use the
CHARMM-GUI file with the solute atom types (`*_atomtypes.itp`) and, for phenol and 2-propanol, the solute bonded terms
(`*_bonded.itp`) added; `BENZ.itp` lists the benzene parameters of the port inline. The two files differ in three terms
that act in these systems (S1):

- the K<sup>+</sup>/Cl<sup>−</sup> pair takes the combination rule in the production runs and the NBFIX correction in
  the umbrella systems;
- the two CTL2-CEL1-CEL1-HEL1 torsions at each oleoyl double bond take the generic X-CEL1-CEL1-X parameters
  (0.45 kcal mol<sup>−1</sup>, n = 1, and 8.5 kcal mol<sup>−1</sup>, n = 2) in the production runs and 6.0 kcal
  mol<sup>−1</sup>, n = 2, in the umbrella systems;
- the eight 1-4 pairs on the 2-propanol methyl carbons (type CG331) take the CGenFF 1-4 parameters in the production
  runs and the normal Lennard-Jones parameters in the umbrella system.

Neither file applies the port's corrections for the pairs of the 2-propanol methine hydrogen (type HGA1) with the lipid
types HAL1, HAL2 and CTL1.

**Production run chain** (`inputs/production/<solute>/`):

| Stage | File | Length | Conditions | Saved coordinates |
|---|---|---|---|---|
| Energy minimization | `mdp/em.mdp` | at most 5000 steepest-descent steps (tolerance 1000 kJ mol<sup>−1</sup> nm<sup>−1</sup>) | - | - |
| NVT, new velocities | `repN/nvt.mdp` (velocity seed differs by replica) | 0.1 ns, 1 fs steps | 303.15 K, constant volume | - |
| NPT | `mdp/npt.mdp` | 0.5 ns | 303.15 K, 1 bar, semi-isotropic | - |
| Production | `mdp/prod.mdp` | 0-200 ns | as NPT | whole system every 100 ps |
| Production, 1 ps frames | `mdp/prod1ps.mdp` | 200-400 ns | as NPT | saved group every 1 ps; whole system every 1 ns |
| Production, 0.1 ps frames (benzene only) | `mdp/prod01ps.mdp` | 400-450 ns | as NPT | saved group every 0.1 ps; whole system every 1 ns |

The saved group (index group BZP for benzene, PRB for phenol and 2-propanol) holds the lipid atoms P, C218 and C316
(1488 atoms) and every solute atom: 2580 atoms in all for benzene and 2-propanol, 2671 for phenol. `repN/start.gro.gz`
is the assembled system that enters minimization. `repN/index.ndx` serves the first four stages, and
`repN/index_prod1ps.ndx` adds the saved group for the 1 ps and 0.1 ps stages; MEMB and SOLV are the thermostat groups.
Each stage starts from the final coordinates of the stage before it; the 200-400 ns and 400-450 ns stages continue from
the checkpoints at 200 ns and 400 ns. The topologies include `../toppar/`, so run `gmx grompp` from inside `repN` with
`-p topol.top`, or from the solute folder with `-p repN/topol.top`.

**Umbrella sampling** (`inputs/umbrella/<solute>/`) uses one solute molecule in a POPC bilayer of the same lipid and ion
composition (S1). The coordinate q is the displacement of the solute center of mass along the bilayer normal from the
center of the lipid phosphorus atoms within 1.5 nm of the pull axis (cylinder geometry), so q = 0 at the local midplane.
In `index.ndx`, P_ALL holds the 496 phosphorus atoms (pull reference), PROBE the solute atoms (pull group; BENZ for
benzene), and MEMB and SOLV the thermostat groups. Run `gmx grompp` from the solute folder with `-p topol.top`.

| Stage | File | What it does |
|---|---|---|
| Start | `start.gro.gz` | assembled system |
| Minimization | `mdp/em.mdp` | steepest descent with lipid position and dihedral restraints |
| Steered sweep A | `mdp/smdA.mdp` | 15 ns, q from −3.0 nm (water) to 0 (midplane) |
| Steered sweep B | `mdp/smdB.mdp` | 15 ns, from the end of sweep A, q from 0 to −3.0 nm |
| Windows | `windows/wKK_D.mdp`, `windows/wKK_E.mdp` | window k restrains q about −0.15k nm with 418.4 kJ mol<sup>−1</sup> nm<sup>−2</sup> for 40 ns |

The phenol and 2-propanol sweeps draw new velocities at 303.15 K. Benzene sweep A starts from the minimized structure
without generated velocities (the thermostat brings the system to 303.15 K), and benzene sweep B continues from it.
Every window draws its own new velocities. Direction D starts its windows from frames of sweep A, and direction E from
frames of sweep B. Windows k = 0-20 exist for benzene and 2-propanol; phenol window k = 20 was not produced, and the
2-propanol k = 20 windows stopped early, so the phenol and 2-propanol profiles use windows k = 0-19. Benzene window
k = 4, direction D, was continued from its checkpoint for a further 40 ns (80 ns in all, two parts) (S1).

Force-field parameter files in `toppar` come from the CHARMM36 (July 2021) GROMACS port and CHARMM-GUI and keep their
original terms of use; please cite the force-field papers given in the article. The `topol.top` files are CHARMM-GUI
output with the molecule counts and include lines of these systems.

## Definitions

- **d**: signed depth (Å) of a solute's heavy-atom centroid from the bilayer midplane.
- **State definitions for entry and exit**: N (water region |d| ≥ 30 Å, core region |d| ≤ 10 Å), W (≥ 26 Å, ≤ 15 Å)
  and B<sub>p</sub> (water 30 Å, core edge at the solute's 1 kT basin edge c<sub>p</sub>: phenol 16.5 Å, 2-propanol
  19.0 Å; written `B` in the tables). For benzene c<sub>p</sub> = 15.0 Å, so its B<sub>p</sub> cell is the
  `edge_scan_core` row with edges 30/15 and the milestoning placement I. The figure files use `B` (key `const.B`) for a
  different quantity: the conformational benchmark B = 1.074 of our previous work (S5).
- **Leaflet states**: gaps A, T and S with half-widths 0, 1.5 and 4.0 Å about the midplane.
- **Estimators**: Hill counting and core-set counting (S3). Hill has no dwell. Core-set discards stretches shorter than
  the dwell. The dwell is 2 ps: 20 frames at 0.1 ps, 10 at 0.2 ps, 4 at 0.5 ps, 2 at 1 ps and one frame at
  2-100 ps. The benzene 50-200 ns comparator used a 2-frame dwell at 100 ps, which gives the same counts as one frame.
- **Direction**: `in` is entry (water region to core region) and `out` is exit (core region to water region).
- **Source time**: the time in which a molecule could make the counted transition (S3). Under Hill it is the
  source-colored frames plus the crossing frame of each event; under core-set it is the summed length of the retained
  source stretches. For leaflet crossing both directions are pooled and the time is counted within membrane episodes.
- **Rates**: `k_per_ns` = n/T<sub>source</sub>, events per ns per molecule (the article uses ps<sup>−1</sup>: divide by
  1000).
- **Ratios**: D<sub>hill</sub> and D<sub>core</sub> are k(W)/k(N) under each estimator; D<sub>BN</sub> is k(B)/k(N);
  E<sub>X</sub> = k<sub>Hill</sub>/k<sub>core-set</sub> at definition X. For leaflet crossing, D<sub>leaf</sub> =
  k(T)/k(S), D<sub>AS</sub> = k(A)/k(S) and `E_gap_<δ>` is E at gap half-width δ. `lo95` and `hi95` are 95%
  replica-jackknife intervals (t with 5 degrees of freedom), and `se_log` is the jackknife standard error of the log
  ratio; `D_leaf_T_S4.5` and `E_S4.5` are the same ratios with S at 4.5 Å. Every interval can be recomputed from the per-replica counts and source times.
- **Windows**: 200-400 ns (full), 200-300 and 300-400 ns (halves, sharing the 300 ns frame), 400-450 ns (the
  sub-picosecond test) and, for the benzene comparator, 50-200 ns.
- **Subsampling**: coarser frame intervals Δt are formed from the saved frames. "phase 0" uses the frames at
  t<sub>0</sub> + kΔt and is the primary series; "all phases pooled" pools every offset as Σn/ΣT<sub>source</sub> and is
  secondary (its per-replica values are sums over offsets); "all frames" means the saved interval itself; "frames saved
  every 100 ps" marks the benzene comparator.
- **Status** (column `status`): the class of a cell by its Hill event count (S9). `main`: 50 or more events (may enter
  the main text); `SI`: 20-49 (Supporting Information or deposited data only); `count_only`: fewer than 20 (count
  reported, no rate). A core-set row is classed by the count of its Hill partner, an all-phase row by the phase-0 row at
  the same Δt (so it can be `count_only` with n ≥ 20), and a ratio takes the lower class of its two cells.
- **Permeability estimators** (S6): P<sub>M</sub>, milestoning; P<sub>sym</sub>, the symmetric milestoning estimate;
  P<sub>H</sub>, the entry-conditioned estimate; P<sub>C</sub>, direct counting of complete crossings; P<sub>I</sub>,
  the inhomogeneous solubility-diffusion (ISD) integral.

## Files in `data/counts`

- `entry_exit_counts.csv` and `leaflet_counts.csv`: one row per cell. `block` is the analysis the cell belongs to:
  `primary` (1 ps frames, 2 ps dwell), `halves`, `frame_interval_scan`, `dwell_scan` (`dwell_frames` varied),
  `basin_scaled_core_edge` (definition B<sub>p</sub>), `edge_scan_water` and `edge_scan_core` (one edge moved at a time,
  entry only), `sub_ps` (benzene, 400-450 ns), `comparator_100ps_50_200ns` (benzene, 50-200 ns, entry only) and, for
  leaflet crossing, `gap_scan` and `gap_4p5_recount` (a recount with S at 4.5 Å, the rounded 95% reach of the
  chain ends in the phenol and 2-propanol systems (4.34 and 4.43 Å); phenol and 2-propanol at 1 ps, drawn in
  Figure S10b, and at 100 ps, and benzene at 100 ps; S11). `dwell_frames` applies to core-set rows; on Hill rows it only pairs the row with its
  core-set partner. `n_rep1`-`n_rep6` and `T_rep1_ns`-`T_rep6_ns` are each replica's events and source time, and
  `T_source_ns` is their sum. `n_upper_to_lower` and `n_lower_to_upper` split leaflet crossings by direction.
- `entry_exit_ratios.csv` and `leaflet_ratios.csv`: the ratios defined above, with the same block, window, Δt and
  subsampling entries.
- `frame_interval_change_estimates.csv`: the frame-interval changes ln D(100 ps) − ln D(1 ps), phase 0, for
  phenol and 2-propanol entry and exit and for leaflet crossing of all three solutes, and for benzene the sub-picosecond
  change ln D<sub>leaf</sub>(0.1 ps) − ln D<sub>leaf</sub>(1 ps) and its slope over 0.1-1 ps, each with a paired
  replica-jackknife standard error and 95% interval. The 1 to 100 ps changes are given under Hill and core-set counting,
  the sub-picosecond change and slope under Hill counting. The benzene entry change of
  Table 1 is a point estimate: ln D<sub>hill</sub> at 100 ps (phase 0) minus ln D<sub>hill</sub> at 1 ps, from
  `entry_exit_ratios.csv`.

## Files in `data/permeability`

Milestones on signed depth are −w, −c, 0, +c and +w. Placements: N (w = 30 Å, c = 10 Å), I (30, 15), W (26, 15) and
B<sub>p</sub> (30 Å, c = c<sub>p</sub>; phenol and 2-propanol). Permeabilities are log<sub>10</sub> P with P in cm
s<sup>−1</sup> (S6).

- `milestoning_cells.csv`: segment counts N_in_lower and N_in_upper (w → c on each side; N_in is their sum), N_out
  (c → w), N_c0 (c → 0), N_0c_upper and N_0c_lower (0 → c; N_0c is their sum); `n_cross`, complete crossings counted at
  ±w; `multi_milestone_steps`, steps that cross more than one milestone; `T_P_ns`, summed replica time (frames × Δt);
  `lambda_w_per_A`, the frame mean of n<sub>w</sub>/(L<sub>z</sub> − 2w); `q_lower`, `q_upper`, `h_upper`, `a`,
  `a_in_lower` and `a_in_upper`, the splitting quantities q<sub>−</sub>, q<sub>+</sub>, h<sub>+</sub>, a and
  a<sub>in</sub>(±) of S6; then each permeability with its 95% interval and status (`P_M_se` is the jackknife standard
  error of log<sub>10</sub> P<sub>M</sub>, and the last `status` column equals the P<sub>M</sub> status). A
  P<sub>M</sub>, P<sub>sym</sub> or P<sub>H</sub> cell is classed by the smallest of N_in, N_out, N_c0 and N_0c (both
  sides pooled); P<sub>C</sub> is classed by `n_cross` and is blank when that class is `count_only`. All-phase cells
  take the class of the phase-0 cell, with counts and T<sub>P</sub> summed over offsets.
- `milestoning_per_replica.csv`: per replica, N_in, `n_cross`, `n_passage` (passages between −w and +w through the
  periodic water slab), T<sub>P</sub>, T<sub>P</sub>λ<sub>w</sub> (ps Å<sup>−1</sup>) and λ<sub>w</sub>.
- `milestoning_transitions_per_replica.csv`: the transition counts between milestones, per replica: the 20 off-diagonal
  entries of the 5 × 5 matrix (the diagonal is zero by construction); −w ↔ +w entries are passages through the periodic
  water slab.
- `milestoning_contrasts.csv`: the permeability contrasts, estimate = log<sub>10</sub> P(a) − log<sub>10</sub> P(b), with
  jackknife `se`, 95% interval and two-sided p. The `a` and `b` entries read "estimator placement|Δt|phase0"; phase0 at
  1 ps is the saved interval. `tested` is false for a contrast with a cell below 50 events. `p_two_sided` is
  unadjusted; the article applies the Holm adjustment over nine contrasts (Δ<sub>place</sub>, Δ<sub>dt</sub>(N) and
  Δ<sub>dt</sub>(W) for each solute), with p = 1 for an untested contrast. The file also holds Δ<sub>water</sub>
  (`Delta_water`, W − N at 1 ps; reported without a decision rule), the memory test log<sub>10</sub>(P<sub>H</sub>/P<sub>M</sub>)
  (`memory_N`, `memory_W`) and the benchmark log<sub>10</sub>(P<sub>M</sub>/P<sub>C</sub>) (`benchmark_N`,
  `benchmark_W`) of S6; for these rows `tested` marks only that every cell holds 50 or more events.
- `isd_comparison.csv`: the ISD value P<sub>I</sub> of the model's central member with its envelope over members, beside
  P<sub>M</sub> at 1 ps.

## Files in `data/model`

The one-dimensional model (S7) has 43 members per solute. It is built from the umbrella profiles and the 100 ps
production depths at 50-200 ns. All model values are phase 0; the central member's all-phase values are not deposited.

- `members.csv`: the free-energy profile each member uses (`mean`, or one direction `D` or `E`), the lag time τ, the
  replica left out of the diffusivity fit (blank when all six were used), whether the profile was refitted with the
  diffusivity (`free_profile`; that refitted profile is not deposited), the random seed and whether the fit converged.
- `diffusivity_profiles.csv`: each member's D(z) at its nodes, in Å<sup>2</sup> ps<sup>−1</sup> (`lnD` is its natural
  log).
- `model_values_central.csv`, `model_values_per_member.csv` and `model_envelopes.csv`: model values at each Δt in
  `dt_ps` (blank for the Δ contrasts and the ISD values), with the Monte Carlo standard error `mc_se` (blank for the ISD
  values, which are integrals) and the member minimum and maximum. Quantity names: `entry_in_*` and `entry_out_*` are
  entry and exit, `leaflet_*` leaflet crossing; `lnD_WN`, `lnD_BN`, `lnD_TS` and `lnD_AS` are natural logs of the ratios
  above, `lnE_X` the natural log of E at definition X, and `lnTN_TW` the natural log of the source-time ratio T(N)/T(W).
  `log10_P_<estimator>_<placement>` are permeabilities in Å ps<sup>−1</sup> (add 4 for cm s<sup>−1</sup>); for benzene
  the placement-B rows equal placement I. `log10_P_I|w30` and `|w26` are the ISD values at water planes 30 and 26 Å,
  from the member's profile without smoothing (`P_I`: the umbrella profile, or the refitted profile for the
  `free_profile` member) or from the same profile smoothed (`P_I_modelG`). `Delta_entry_in`,
  `Delta_entry_out` and `Delta_leaflet_TS` are ln D(100 ps) − ln D(1 ps); `Delta_dt_<placement>` is log<sub>10</sub>
  P<sub>M</sub>(1 ps) − log<sub>10</sub> P<sub>M</sub>(100 ps); `Delta_place` and `Delta_water` are the I − N and
  W − N contrasts of log<sub>10</sub> P<sub>M</sub> at 1 ps.
  Values below 1 ps and for leaflet gap A lie outside the model's range of validity (S7).
- `model_change_cases.csv`: the model's values for the nine frame-interval changes that the article compares with the
  counts (entry and exit for phenol and 2-propanol, leaflet crossing for benzene, and Δ<sub>dt</sub>(N) and
  Δ<sub>dt</sub>(W) for phenol and 2-propanol) and for benzene entry and exit, which are shown beside their counts and
  are not part of that comparison (S7): the central value, Monte Carlo error, envelope, whether the direction is robust across members
  (`robust`), the sign of the model change (`model_sign`) and the weak-envelope flag (S7).
- `checks_fit_convergence.csv`: for each member's diffusivity fit, whether it converged by the rule of S7, how the
  optimizer stopped (`stop_type`), the number of iterations, the relative change of the log-likelihood between the last
  two accepted iterates, the largest parameter change of one Newton step and whether the numerical Hessian is positive
  definite.
- `checks_step_halving.csv`: the step-halving gate of S7. The central member's values at the full integration step and at
  half the step, at Δt = `dt_ps`, with their difference (half − full); `passed` is true when every absolute difference
  of the solute is below 0.01. `entry_in_lnD` and `entry_out_lnD` are ln D<sub>hill</sub> for entry and exit,
  `leaflet_lnD` is ln D<sub>leaf</sub> under Hill, and `log10_P_M_N` is log<sub>10</sub> P<sub>M</sub> at placement N with
  P in Å ps<sup>−1</sup>.
- `checks_lag.csv` and `checks_lag_profile_tau500.csv`: the lag checks of S7 for the mean profile fitted to all six
  replicas. The first file gives the largest absolute change of ln D(z) between the fit at τ = 100 ps and the fits at
  200 ps and at 500 ps, and whether the 500 ps fit converged; the second gives the ln D(z) profile fitted at τ = 500 ps.
- `checks_counting_gates.csv`: the counting gates of S7 for each member's model trajectories, for the central member
  counted at all phases and for the half-step run of the step-halving gate: whether the one-frame core-set count equals
  the Hill count in every chain, whether the milestone N<sub>in</sub> equals the Hill entry count at Δt ≤ 1 ps, and the
  largest difference between them at coarser Δt. The half-step run counts milestones at 1 ps only, so its last column
  is blank.

## Profiles

`data/profiles/free_energy_<solute>_direction_<D|E>.dat` holds columns q (nm), the reduced depth ζ = q/1.966 nm (half
the phosphate-phosphate distance of the starting bilayer, S1), ΔG (kcal mol<sup>−1</sup>) and its 95% lower and upper
bounds, on 200 equal bins, zeroed on the bulk-water band q ∈ [−3.0, −2.6] nm. The analysis uses q and ΔG only, on the
finite rows with q ≤ 0 (d = −10q in Å). Bins without sampling hold `nan`. The 2-propanol direction E histogram extends
to q = +4.11 nm, so its bins are about twice as wide as in the other files and its rows above q = 0.29 nm are `nan`.

## Figure values

Each file in `data/figures` lists every value its figure drew: one row per value, with `index` giving the position
within an array (blank for single values, "i,j" for two-dimensional arrays; named sub-values extend the key) and a short
note (blank where the key says enough). Key prefixes are internal identifiers and do not follow the figure numbering.

## License

The data, tables, documentation, run-parameter files, index files, topologies other than the force-field parameter
files, and start coordinates are licensed under CC BY 4.0 (see `LICENSE.md`). Please cite the article and the archived
release when you use them.
