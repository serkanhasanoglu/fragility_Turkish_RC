# Fragility functions for Turkish RC buildings

This repository provides the fragility function parameters derived in:

> Hasanoğlu S, Ozsarac V, O'Reilly GJ. *Seismic fragility functions for Turkish reinforced concrete buildings using simulated building portfolios and next-generation intensity measures.* Submitted for publication.

The file `taxonomy_fragility.xlsx` gives log-normal fragility functions for 33 classes of Turkish infilled reinforced concrete (RC) frame buildings. The functions of each building class were derived from multiple-stripe analysis of 100 three-dimensional building models, using hazard-consistent ground-motion records.

## Building classes

| Design class | Construction period | Design codes | Storeys | Lateral load coefficient β |
|---|---|---|---|---|
| `tr_7599` | before 2000, non-ductile | TBEC-1975, TS500-1984 | 2, 4, 6 | 0.064 (single value) |
| `tr_0018_dch` | 2000–2018, high ductility | TBEC-1998, TS500-2000 | 2, 4, 6 | 0.025 to 0.125 |
| `tr_post18_dch` | after 2018, high ductility | TBEC-2018, TS500-2000 | 2, 4, 6 | 0.025 to 0.15 (2 storeys), 0.125 (4 storeys), 0.10 (6 storeys) |

## File contents

| Sheet | Intensity measure (IM) |
|---|---|
| `taxonomy_fragility` | Conditioning IM of each building class: Sa_avg2(T\*) for `tr_7599`, FIV3(T\*) for the ductile classes |
| `conv_PGA`, `conv_PGV`, `conv_SA(0.3)`, `conv_SA(0.6)`, `conv_SA(1.0)` | Converted IMs, for a site in Zeytinburnu, Istanbul |

| Column | Description |
|---|---|
| `building_class` | Building class label |
| `IM` | Conditioning IM; the value in parentheses is the conditioning period T\* in s |
| `EDP` | Engineering demand parameter: `PSD` (peak storey drift) or `PSD/DI` (PSD for DS1, damage index for DS2 to DS5) |
| `n_stories` | Number of storeys |
| `beta` | Lateral load coefficient β |
| `n_buildings` | Number of building models |
| `target_IM` | Converted IM (converted sheets only) |
| `unit` | Unit of the medians |
| `theta_DS1` … `theta_DS5` | Median IM of each damage state |
| `sigma_DS1` … `sigma_DS5` | Total log-standard deviation of each damage state |

The values are rounded to two decimals. DS5 is defined for the ductile classes only.

## Intensity measures

- **Sa_avg2(T\*)**: average spectral acceleration, i.e. the geometric mean of the spectral accelerations from 0.2T\* to 2T\*, in g.
- **FIV3(T\*)**: filtered incremental velocity (Dávalos and Miranda 2019), in cm/s.
- **PGA** in g, **PGV** in cm/s, **SA(T)** in g (5% damping).

## Damage states

| | Non-ductile (`tr_7599`) | Threshold | Ductile (`tr_0018_dch`, `tr_post18_dch`) | Threshold |
|---|---|---|---|---|
| DS1 | Slight structural and infill damage | 0.7 PSD_y | No structural, slight infill damage | PSD = 0.2% |
| DS2 | Moderate structural and infill damage | 1.5 PSD_y | Slight structural, heavy infill damage | DI = 0.01 |
| DS3 | Heavy structural and infill damage | 0.5 (PSD_y + PSD_u) | Moderate structural damage, infill collapse | DI = 0.075 |
| DS4 | Collapse | PSD_u | Heavy structural damage, infill collapse | DI = 0.15 |
| DS5 | – | – | Collapse | DI = 0.70 |

PSD_y and PSD_u are the yield and ultimate drifts obtained from the pushover analysis of each building model.
