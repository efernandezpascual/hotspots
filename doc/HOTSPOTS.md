Subtropical refugia in Atlantic Europe become invasion hotspots under
climate change
================









<div class="aam-notice">

Author’s version of the accepted manuscript. Version of record:
Casado-Valledor et al. (2026) *Journal of Biogeography*,
<https://doi.org/10.1111/jbi.70445>

</div>

Jorge Casado-Valledor<sup>1,2</sup>, Adrián Lázaro-Lobo<sup>1,2</sup>
(<https://orcid.org/0000-0002-0509-2085>), Víctor
González-García<sup>1,2</sup> (<https://orcid.org/0000-0002-8949-7943>),
Eduardo Fernández-Pascual<sup>1,2</sup>
(<https://orcid.org/0000-0002-4743-9577>)

1 Department of Organismal and Systems Biology, University of Oviedo,
Oviedo/Uviéu, Asturias, Spain; 2 Biodiversity Research Institute (IMIB),
University of Oviedo - CSIC - Principality of Asturias, Mieres,
Asturias, Spain.

Correspondence: Eduardo Fernández-Pascual, Dpto. de Biología de
Organismos y Sistemas, c/ Catedrático Rodrigo Uría s/n, E-33071
Oviedo/Uviéu, Asturias, Spain. Email: <fernandezpeduardo@uniovi.es>.
Telephone: +34985104781.

**Running title**: Subtropical hotspots of Atlantic Europe

# Abstract

**Aim:** Climate change is expanding subtropical conditions into
temperate regions, but it is unclear whether the climatic refugia of
relict subtropical floras will remain safe havens or become focal points
of ecological change. We assessed how climate change will affect the
hotspots of subtropical ferns in Atlantic Europe and their climatic
suitability for subtropical invasive plants, disentangling the effects
of winter warming and summer drying.

**Location:** Iberian Atlantic region (northwestern Iberian Peninsula),
Atlantic Europe.

**Taxon:** Ferns (nine native relict species) and angiosperms (nine
invasive subtropical species).

**Methods:** We fitted Random Forest species distribution models with
winter minimum temperature, driest-month precipitation and soil pH,
evaluated them with spatial block cross-validation, and projected them
to 2071–2100 under three shared socioeconomic pathways (SSPs) and a
control scenario combining SSP5-8.5 winter temperatures with present-day
summer precipitation. Native and invasive hotspots were cells where at
least seven of the nine species of each group were predicted to be
present.

**Results:** Native hotspots covered 5.4% of the region along the humid
coast, whereas invasive hotspots were almost twice as extensive and
extended to drier coastal areas. Under the SSPs, native hotspot area
remained broadly stable, but the hotspots shifted spatially, so that
40–86% of present-day cells lost their hotspot status. Present-day
native hotspots became climatically suitable for one to two additional
invasive species in all model replicates. Native ferns lost area only
under summer drying, whereas invasive species gained area in all
scenarios and responded mainly to winter temperature.

**Main conclusions:** Mild winters favor both relict ferns and
subtropical invaders, but summer drying separates them, making
present-day refugia less suitable for relict ferns and more suitable for
invaders. Atlantic subtropical refugia are projected to shift and
converge climatically with invasive species, making the protection and
monitoring of present-day refugia a conservation priority.

# Keywords

biological invasions; climatic refugia; Iberian Peninsula;
laurophyllisation; relict ferns; species distribution models;
subtropicalization; summer drought; Tertiary relict flora; temperate
ecosystems

# Introduction

Climatic refugia are increasingly recognized as critical reservoirs of
biodiversity under global change (Pradhan et al., 2023). In Atlantic
Europe, local subtropical enclaves maintained by mild winters and
persistent atmospheric humidity harbor relict floras of paleotropical
origin (Allorge & Allorge, 1941; Ben-Menni Schuler et al., 2022;
Fernández Ordóñez et al., 2003; Körner, 2013; Santos et al., 2026).
However, warming may simultaneously favor the persistence of these
relict floras and the expansion of climate-tracking invaders,
potentially transforming such refugia from safe havens into centers of
ecological change. Across temperate latitudes, warming is facilitating
the expansion of (sub)tropical species, as rising temperatures reduce
the thermal barriers that historically limited their spread (Osland et
al., 2023). In European regions dominated by deciduous forests, warming
can promote locally dominant evergreen vegetation (González-García et
al., 2024), contributing to a transition between functional ecosystem
types. This transition can be driven by native species expansion, but
also by invasive subtropical plants (Fehr et al., 2024). At the same
time, native deciduous forest species in Europe are projected to shift
their distributions northward under climate change, with some
experiencing range contractions (Buras & Menzel, 2019; Dyderski et al.,
2025). These trends toward subtropicalization can ultimately lead to
laurophyllisation, a biome shift from deciduous to evergreen forests
that may alter ecosystem functions and affect native diversity (Fehr et
al., 2024).

The current subtropicalization of European ecosystems has historical
analogs. During the Tertiary, Europe hosted a paleotropical flora
thriving in subtropical laurel forests (Ben-Menni Schuler et al., 2022).
Late Cenozoic cooling caused the fragmentation and extinction of
numerous paleotropical species and ecosystems (Ben-Menni Schuler et al.,
2022; Honrado et al., 2001; Suárez-Santiago et al., 2024). The
survivors, known as Tertiary relict floras, are now mainly restricted to
warm and humid refugia in southwestern Eurasia (Milne & Abbott, 2002),
including the Hyrcanian region of Iran (Gholizadeh et al., 2020) and the
Colchis on the eastern coast of the Black Sea (Novák et al., 2025). In
the Atlantic Ocean, the Macaronesian archipelagos host relict laurel
forests and a rich paleotropical flora, including thermophilous ferns
(Fernández-Palacios et al., 2011; Santos et al., 2026). Yet the
dependence of subtropical relicts on atmospheric humidity makes them
increasingly vulnerable as humidity patterns deteriorate, potentially
weakening hygrophilous elements and favoring more xerophilous taxa
(Ferreiro-Lera et al., 2026; Pulido et al., 2008).

Within Atlantic Europe, the largest concentration of subtropical relict
flora can be found in the warm and humid Iberian coastal regions
(Allorge & Allorge, 1941; Ben-Menni Schuler et al., 2022; Fernández
Ordóñez et al., 2003). The Iberian Atlantic region, in the northwestern
Iberian Peninsula, is a center of diversity for thermophilous ferns
(Pérez Carro, 1991) and forest ecosystems, including evergreen and
laurel forests (González-García et al., 2024). Unlike Macaronesia, where
laurel forests have persisted since at least the Early Pleistocene
(Góis-Marques et al., 2018), the Iberian Atlantic region lost many
ancient subtropical species during the late Cenozoic, becoming a
fragmented continental refugium (Ben-Menni Schuler et al., 2022; Santos
et al., 2026; Suárez-Santiago et al., 2024). Today, the same oceanic
climate that creates a climatic refugium for relict species also makes
the region a hotspot for biological invasions (Lázaro-Lobo et al.,
2024). Previous studies suggest that coastal and lowland sectors of
Atlantic Iberia may be particularly susceptible to future colonization
by subtropical invasive plants (Lázaro-Lobo et al., 2025). The diversity
of thermophilous relicts and biological invasions makes the Iberian
Atlantic region a key system for monitoring subtropicalization processes
in Europe, both now and as climate change accelerates (Ferreiro-Lera et
al., 2026).

In this context, the present work analyzes the distribution and future
trajectory of subtropical hotspots in the Iberian Atlantic region, i.e.,
the core areas of these refugia where most native subtropical species
are predicted to be present, as a potential leading edge for functional
ecosystem change in Europe. We hypothesize that native subtropical
hotspots will be affected by projected climate change, and especially by
drying trends. Specifically, we predict that under climate change
scenarios, hotspot conditions will move across the landscape, current
hotspot sites will lose their hotspot character, and these sites will
become climatically suitable for more invasive species. We test these
predictions by compiling a list of native and invasive subtropical
floristic elements in the Iberian Atlantic region, characterizing their
current geographic and climatic space, and simulating their expected
distribution changes under future climatic scenarios, including a
control scenario that isolates the effect of summer drying from that of
winter warming.

# Materials and Methods

Data curation, visualization and analysis were conducted using R version
4.5.0 (R Core Team, 2025), with the packages *tidyverse* (Wickham et
al., 2019), *sf* (Pebesma, 2018), *terra* (Hijmans, 2025), *biomod2*
(Guéguen et al., 2026) and *blockCV* (Valavi et al., 2019). The R code
was reviewed and debugged with the assistance of Claude (Anthropic,
models Claude Sonnet 5.5 and Claude Opus 5.5); all analyses were run and
verified by the authors, who take full responsibility for the results.
Original datasets and analysis code are available in Zenodo (see data
availability section). Botanical names in this study follow the World
Checklist of Vascular Plants (Govaerts et al., 2021).

## Study area

This study focuses on the Iberian Atlantic region, which includes the
territories with a temperate macroclimate in the northwestern Iberian
Peninsula (González-García et al., 2024) (**Fig. 1**). Characterized by
mild temperatures, high annual precipitation, and strong oceanic
influence, this region represents the southwestern limit of Atlantic
Europe. It is broadly equivalent to the Cantabrian Mixed Forests
ecoregion of Olson et al. (2001), to the Iberian part of the European
Atlantic province of Rivas-Martínez et al. (2017) (i.e., the
Orocantabrian subprovince and parts of the Cantabro-Atlantic
subprovince) and to the Iberian section of the Atlantic biogeographical
region of the European Environment Agency.

<figure id="fig1">
<img src="../results/figures/fig1_study_area.png" style="width:100.0%"
alt="Figure 1 Study area and occurrence records. The Iberian Atlantic region (black outline) is shown over elevation (gray shading; darker shades indicate higher elevation). Points are the occurrence records of the nine native ferns (green circles) and the nine invasive species (brown triangles) included in this study. The inset shows the location of the region in southwestern Europe." />
<figcaption aria-hidden="true"><strong>Figure 1</strong> Study area and
occurrence records. The Iberian Atlantic region (black outline) is shown
over elevation (gray shading; darker shades indicate higher elevation).
Points are the occurrence records of the nine native ferns (green
circles) and the nine invasive species (brown triangles) included in
this study. The inset shows the location of the region in southwestern
Europe.</figcaption>
</figure>

## Selection of native subtropical fern species

For the native subtropical floristic element, we selected a set of
hygro-thermophilous fern species to serve as indicators of Iberian
Atlantic subtropical conditions. Species selection followed two
criteria. First, species had to be distributed mainly in Macaronesia and
Atlantic Europe, or only in Atlantic Europe, excluding widespread and
subcosmopolitan taxa. Second, climatic conditions across their
distribution had to be coherent with oceanic subtropical conditions,
characterized by mild winters with limited frost occurrence and humid
summers without marked drought, thus excluding sub-Mediterranean taxa.
The final list included nine species: *Culcita macrocarpa*, *Davallia
canariensis*, *Dryopteris aemula*, *Dryopteris corleyi*, *Dryopteris
guanchica*, *Hymenophyllum tunbrigense*, *Thelypteris pozoi* (=
*Leptogramma pozoi*, *Stegnogramma pozoi*), *Trichomanes speciosum* (=
*Vandenboschia speciosa*) and *Woodwardia radicans* (**Fig. 2**). Four
of them (*C. macrocarpa*, *D. corleyi*, *T. speciosum* and *W.
radicans*) are listed as Species of Community Interest in Annex II of
the Habitats Directive (Council Directive 92/43/EEC).

<figure id="fig2">
<img src="../results/figures/fig2_species_photos.jpg"
style="width:100.0%"
alt="Figure 2 The nine native ferns studied. Photographs: the authors." />
<figcaption aria-hidden="true"><strong>Figure 2</strong> The nine native
ferns studied. Photographs: the authors.</figcaption>
</figure>

## Curation of native species occurrence points

Occurrence data for the chosen native species were obtained from GBIF
(GBIF.org, 2026). To prioritize data quality, only herbarium records
were downloaded, using the GBIF plugin for QGIS. Since herbarium records
may have low coordinate accuracy, each record was curated and
re-assigned to a more precise coordinate by reviewing the specimen’s
original site name, elevation, and aerial photographs to identify
suitable habitats. These herbarium records were complemented with
*iNaturalist* observations, which were accessed directly to confirm
their identification and wild status through careful review of the
available photographs. The final dataset contained 2,385 records for the
nine species (**Fig. 1**). To reduce spatial autocorrelation, only one
occurrence per species and 30 arc-second grid cell was used for modeling
(1,148 grid cells with presence). The GBIF download cited here
(GBIF.org, 2026) reproduces both sources (preserved specimens and
iNaturalist research-grade observations of the study species in Spain
and Portugal) and includes records later removed during curation;
observations without research grade or with restrictive licenses, which
are not shared with GBIF, are not included.

## Selection of invasive subtropical species

To evaluate biological invasions within the distribution area of the
native subtropical ferns, we created a parallel list of invasive plant
species prioritizing those with subtropical bioclimatic affinities. For
the creation of the list, all invasive species recorded in the Iberian
Atlantic region were initially considered (Lázaro-Lobo et al., 2024).
Species were retained only when the majority of their occurrences (\>
50%) were located within the presence area of the native subtropical
ferns (cells where at least one native species is predicted present,
calculated with species distribution models, see below), ensuring
climatic affinity with the subtropical refugia. To calculate this
overlap, we used *iNaturalist* observations, as invasive species are
underrepresented in local herbarium records and other traditional
botanical datasets (Fernández-Pascual et al., 2025). Subsequently, a
habitat-based filter was applied to ensure ecological comparability with
native subtropical ferns. Because these ferns are predominantly
associated with forest ecosystems, only forest-associated invasive
species were retained, while taxa linked to other habitat types (e.g.,
grasslands, wetlands, or rocky cliffs) were excluded. In a final step,
only species originating from tropical or subtropical regions were
retained, with their biogeographical status verified using POWO (2026).
Following the application of these climatic, ecological, and
biogeographical filters, nine invasive subtropical species were
retained: *Crocosmia* × *crocosmiiflora*, *Delairea* *odorata*,
*Euonymus* *japonicus*, *Hedychium* *gardnerianum*, *Ligustrum*
*ovalifolium*, *Phoenix* *canariensis*, *Potentilla* *indica*,
*Trachycarpus* *fortunei* and *Tradescantia* *fluminensis*. These
criteria ensure that the list includes the invaders most likely to
threaten the native refugia.

## Curation of invasive species occurrence points

Once the list of invasive species was constructed, we created an
occurrence dataset following exactly the same procedure as for the
native species in the previous section (GBIF.org, 2026). Observation
photographs and notes were carefully reviewed to remove any cultivated
individuals, keeping only those growing in naturalized conditions. The
final number of occurrences in the dataset was 1,995 records for 9
species (1,501 grid cells with presence) (**Fig. 1**).

## Pre-processing of environmental predictor variables

Present-day climate was described with the 19 bioclimatic variables of
CHELSA v2.1 for 1981–2010 (Karger et al., 2017) and five variables of
CHELSA-BIOCLIM+ (Brun et al., 2022): near-surface relative humidity
(hurs), vapor pressure deficit (vpd), cloud area fraction (clt), climate
moisture index (cmi) and frost change frequency (fcf). Soil was
described with topsoil (0–5 cm) pH and sand content from SoilGrids 2.0
(Poggio et al., 2021). All layers were cropped to the study region,
converted from scaled integers to physical units (°C, mm, pH), and
resampled to the 30 arc-second CHELSA grid. In SoilGrids, cells without
a soil estimate (urban areas and water bodies, 4.0% of the region) were
coded as zero; these cells were set to missing and then filled with the
mean of the neighboring cells, so that all species records received
realistic soil values instead of a pH of zero.

## Selection of environmental predictor variables

The 26 candidate variables were extracted at all occurrence records and
evaluated with four criteria: (1) pairwise Pearson correlation
(variables with \|r\| \> 0.7 were considered redundant); (2) the
structure of a principal component analysis; (3) ecological
interpretability for the group of studied species; and (4) for the
variables with future projections, the extent to which their future
values fall outside the present-day range of the study region, which
would force the models to extrapolate (Elith et al., 2010). The final
predictors were the minimum temperature of the coldest month (BIO6),
representing the frost limit; the precipitation of the driest month
(BIO14), representing summer drought; and topsoil pH. The three are
weakly correlated with each other (\|r\| ≤ 0.16). BIO6 and BIO14 each
represent a group of collinear candidates, whereas pH is not collinear
with any other candidate variable. Relative humidity, vapor pressure
deficit, cloud cover and climate moisture index have no future
projections in CHELSA-BIOCLIM+, so they cannot be used in projective
models. The mean temperature of the warmest quarter (BIO10), the
variable with future projections most correlated with vapor pressure
deficit (r = 0.93), was evaluated as a proxy of summer evaporative
demand, but its 2071–2100 values exceed the present-day maximum of the
study region in 11%, 59% and 82% of the region under SSP1-2.6, SSP3-7.0
and SSP5-8.5, respectively. It was therefore excluded, and summer
warming is not represented in the models. Sand content was not collinear
with pH (r = −0.18) but was collinear with precipitation seasonality
(BIO15, r = 0.81) and was not retained. Variable selection is described
in detail in **Appendix S1**.

## Species distribution models

Only records within the Iberian Atlantic study region were used for
distribution modeling and projection. Models were fitted with the R
package *biomod2* (Guéguen et al., 2026). For each species,
pseudo-absences were drawn at random across the study region in the same
number as the grid cells with presence (prevalence 0.5) (Barbet-Massin
et al., 2012). Model performance was assessed with spatially blocked
cross-validation (Roberts et al., 2017) using the R package *blockCV*
(Valavi et al., 2019): presences and pseudo-absences were grouped in
square blocks of 25 km, which were assigned at random to five folds, and
the procedure was repeated with five independent sets of pseudo-absences
(25 validation folds per species). Blocks of 25 km were used as a
compromise because larger blocks would leave too few independent blocks
in this narrow, elongated region. Two tree-based machine-learning
algorithms were compared, Random Forest (RF) (Breiman, 2001) and
Generalized Boosted Models (GBM) (Friedman, 2001), which capture complex
responses, include mechanisms against overfitting and perform well in
benchmark comparisons (Valavi et al., 2022) and in previous studies in
the same region (González-García et al., 2026; Lázaro-Lobo et al.,
2025). Performance was measured with the area under the ROC curve (AUC)
and the True Skill Statistic (TSS) (Allouche et al., 2006). The two
algorithms performed similarly: the mean difference in TSS between them,
computed within each fold, ranged from −0.06 to +0.08 across species,
with no consistent advantage of GBM. Under spatial block
cross-validation, the RF models had a mean AUC of 0.70–0.92 and a mean
TSS of 0.20–0.72 across species; TSS was above 0.48 for 15 of the 18
species and below 0.4 for *Dryopteris corleyi*, *Euonymus japonicus* and
*Ligustrum ovalifolium*. RF was used for the projections because it
could be fitted for all the species, whereas GBM could not be fitted for
the two species with the fewest records (*Phoenix canariensis* and
*Trachycarpus fortunei*). Model selection, validation and outputs are
described in detail in **Appendix S2**.

## Simulated climatic scenarios

Future climate (2071–2100) was represented by three shared socioeconomic
pathways spanning low to high radiative forcing: SSP1-2.6 (sustainable
development), SSP3-7.0 (regional rivalry) and SSP5-8.5 (fossil-fueled
development). For each scenario, BIO6 and BIO14 were averaged across the
global climate models of the ISIMIP3b protocol available in CHELSA v2.1
(Lange, 2019). Model MPI-ESM1-2-HR was excluded from all scenarios
because its projected BIO6 decreased from SSP1-2.6 to SSP5-8.5, contrary
to the expected increase of warming with forcing, which we interpret as
anomalous behavior, inconsistent with the other four models; the
ensemble was thus built from GFDL-ESM4, IPSL-CM6A-LR, MRI-ESM2-0 and
UKESM1-0-LL, the same four models in all scenarios. Averaged over the
study region, BIO6 rises from 1.9 °C in the present to 2.7, 4.3 and 4.7
°C, and BIO14 decreases from 44.2 mm to 42.0, 36.6 and 34.7 mm under
SSP1-2.6, SSP3-7.0 and SSP5-8.5, respectively. Soil pH was kept
constant. We also defined a fourth ‘Subtropical’ scenario that combines
the BIO6 of SSP5-8.5 with present-day BIO14. This is not a forecast but
a control: it differs from SSP5-8.5 only in summer precipitation, so the
comparison of the two scenarios isolates the effect of summer drying
from that of winter warming.

## Projected species distributions under climatic scenarios

The projective models were fitted with RF and all the data of each
species, with present-day predictors, and were then projected without
refitting onto the future scenarios. To account for the variability
caused by the random pseudo-absences, the final model of each species
was fitted 11 times (replicates), each with its own set of
pseudo-absences, generated with a different random seed. Each replicate
was converted to presence/absence with the cutoff that maximizes TSS on
its calibration data (0.42–0.57 across species and replicates). The
contribution of each predictor was estimated with the permutation
procedure of *biomod2* (one minus the correlation between the
predictions with the original and the permuted values of the predictor;
**Appendix S2**). The maps shown in the figures are the consensus of the
replicates: a cell was considered present if at least 6 of the 11
replicates predicted it. In the future scenarios, predictors outside
their present-day range in the study region occurred in at most 3.2% of
the region (BIO6 under SSP5-8.5 and the Subtropical scenario) and in at
most 2.8% of the native hotspot cells (**Appendix S2 and S3**).

## Definition of native and invasive subtropical hotspots

Native hotspots were defined as those grid cells where at least seven of
the nine native species were predicted present. The threshold was
selected from the distribution of present-day native richness: it is the
last richness level before the first transition between consecutive
levels with a decline in the number of cells greater than 50% (from
seven to eight species, −68.5%). Although the focus of our research
questions is on the present-day native hotspots, for descriptive
purposes, invasive hotspots were defined in the same way using the
predicted presence of seven out of nine invasive species. The process of
hotspot definition is described in detail in **Appendix S3**.

## Native hotspots under climatic scenarios

Three metrics were calculated to describe the fate of the native
hotspots in each scenario: (1) the total hotspot area; (2) the
percentage of present-day hotspot cells that are no longer hotspots; and
(3) the mean number of invasive species in the present-day hotspot cells
under each scenario. Because the hotspots move between scenarios, their
total area (metric 1) can increase or decrease. However, since relict
fern species depend on the long-term stability of forest cover, their
fate within their present distribution (metrics 2 and 3) is most
relevant for assessing their future conservation, as we assume that they
are likely to persist but not to colonize new sites. All metrics were
calculated separately with each of the 11 replicate model runs, and the
changes with respect to the present were calculated within each
replicate. We report the mean of the replicates, their minimum and
maximum, and the number of replicates in which a metric increases or
decreases. The robustness of the results was assessed by recalculating
the metrics with hotspot thresholds from five to eight native species,
and without the three species whose models had a spatial validation TSS
below 0.4 (*Dryopteris corleyi*, *Euonymus japonicus* and *Ligustrum
ovalifolium*); in the latter case the hotspot threshold was lowered to
six of the eight remaining native species, so that at most two native
species may be absent from a hotspot cell, as in the main analysis
(**Appendix S3**).

# Results

## Native and invasive presence area and hotspots in the present

We modeled the Iberian Atlantic subtropical area based on the predicted
occurrence of native subtropical fern species (**Fig. 3a**). The native
presence area, where at least one species from our list was predicted
present, covered 34.5% of the region and occurred along both the
Atlantic and Cantabrian coasts, advancing toward the interior in some
river valleys. However, the native hotspots (5.4% of the region), where
at least seven of the nine species were predicted present, were more
restricted and concentrated in three coastal areas: (1) the coast around
Cape Finisterre in western Galicia; (2) the Costa Ártabra and Rías Altas
in northern Galicia; and (3) a long and discontinuous coastal strip from
the mouth of the Nalón River in Asturias to Gipuzkoa in the Basque
Country. The presence area of the invasive species (**Fig. 3b**) was
similar in extent (38.5%) but penetrated deeper into some river valleys.
Invasive hotspots were almost twice as extensive as native hotspots
(10.3%) and formed a more continuous coastal strip, which extended along
the Atlantic coast into northern Portugal, where native hotspots were
almost absent.

<figure id="fig3">
<img src="../results/figures/fig3_model_maps.png" style="width:100.0%"
alt="Figure 3 Present-day predicted distribution of (a) the nine native ferns and (b) the nine invasive species. Light colors: cells where one to six species of the group are predicted present; dark colors: hotspots, where at least seven of the nine species are predicted present. Maps are the consensus of 11 model replicates (a species is predicted present in a cell when at least 6 of 11 replicates predict it)." />
<figcaption aria-hidden="true"><strong>Figure 3</strong> Present-day
predicted distribution of (a) the nine native ferns and (b) the nine
invasive species. Light colors: cells where one to six species of the
group are predicted present; dark colors: hotspots, where at least seven
of the nine species are predicted present. Maps are the consensus of 11
model replicates (a species is predicted present in a cell when at least
6 of 11 replicates predict it).</figcaption>
</figure>

## Present climatic space of the native and invasive species

We described the climatic space of the subtropical species (**Fig. 4**)
using BIO6 (the minimum temperature of the coldest month, representing
the frost filter) and BIO14 (the precipitation of the driest month,
representing the drought filter). The presence areas, where at least one
native or invasive species was predicted present, were separated from
the rest of the region mainly along the temperature axis, starting at
minimum temperatures of around 0 °C. The hotspots, where at least seven
of the nine species of each group were predicted present, showed the
same dependence on temperature and started at minimum temperatures of
around 4–5 °C. The differences between native and invasive species were
expressed mainly along the precipitation axis. Invasive areas covered
the whole precipitation gradient, whereas native areas were largely
absent from its driest extreme. This contrast was clearest in the
hotspots: native hotspots were restricted to cells where the driest
month received more than about 40 mm, whereas invasive hotspots extended
to the warm and dry conditions of the Portuguese coast (BIO6 \> 5 °C,
BIO14 \< 40 mm), where projected native hotspots are almost absent
(**Fig. 3**).

<figure id="fig4">
<img src="../results/figures/fig4_climate_space.png"
style="width:100.0%"
alt="Figure 4 Climate space of the study region defined by the minimum temperature of the coldest month (BIO6) and the precipitation of the driest month (BIO14). Each point is a grid cell: all the cells of the region (gray), cells where one to six native or invasive species are predicted present (presence area; light green and light gold) and hotspot cells (dark green and dark gold). Points are semi-transparent and drawn in the order region, invasive, native, so later classes may partly hide earlier ones." />
<figcaption aria-hidden="true"><strong>Figure 4</strong> Climate space
of the study region defined by the minimum temperature of the coldest
month (BIO6) and the precipitation of the driest month (BIO14). Each
point is a grid cell: all the cells of the region (gray), cells where
one to six native or invasive species are predicted present (presence
area; light green and light gold) and hotspot cells (dark green and dark
gold). Points are semi-transparent and drawn in the order region,
invasive, native, so later classes may partly hide earlier
ones.</figcaption>
</figure>

## Simulated future scenarios for individual species

The native and invasive subtropical species had contrasting responses
under the future climatic scenarios (**Fig. 5**). All invasive species
were projected to gain area in all scenarios, whereas native species
showed mixed responses. For most species, the magnitude of change
increased with radiative forcing, from SSP1-2.6, under which changes in
the native species were smallest (−2% to +49%), to SSP3-7.0 and
SSP5-8.5, which produced similar patterns of different magnitudes. Under
these two scenarios, four native species lost area (*Dryopteris aemula*,
*Hymenophyllum tunbrigense*, *Thelypteris pozoi* and *Trichomanes
speciosum*; −13% to −48%), whereas the other five gained area. These
included three of the four species listed in the Habitats Directive
(*Culcita macrocarpa*, *Dryopteris corleyi* and *Woodwardia radicans*;
the model of *D. corleyi* was poorly validated), which were projected to
gain area under all scenarios, whereas the fourth, *T. speciosum*, was
among the species that lost area. In the Subtropical scenario, which
differs from SSP5-8.5 only in summer precipitation, all species gained
area, including the four native species that lost area under SSP5-8.5
(+17% to +67%). In contrast, the invasive species showed no consistent
difference between the two scenarios, with some gaining more and others
less under the Subtropical scenario. Thus, summer drying accounted for
the projected losses of native ferns and reduced the gains of most of
the others (seven of the nine native species gained more area under the
Subtropical scenario than under SSP5-8.5), whereas the invasive species
were less sensitive to it. Consistently, summer precipitation was the
most important predictor only for the four native species that lost
area, whereas winter temperature was the main predictor of all invasive
species (**Appendix S2**).

<figure id="fig5">
<img src="../results/figures/fig5_species_heatmap.png"
style="width:100.0%"
alt="Figure 5 Percentage change in the predicted area of each species in each future scenario with respect to the present (in brackets, present-day potential area). Areas are calculated from the consensus maps of 11 replicates. The color scale is capped at ±100%; labels give the actual values. Subtropical: winter temperature (BIO6) of SSP5-8.5 with present-day summer precipitation (BIO14)." />
<figcaption aria-hidden="true"><strong>Figure 5</strong> Percentage
change in the predicted area of each species in each future scenario
with respect to the present (in brackets, present-day potential area).
Areas are calculated from the consensus maps of 11 replicates. The color
scale is capped at ±100%; labels give the actual values. Subtropical:
winter temperature (BIO6) of SSP5-8.5 with present-day summer
precipitation (BIO14).</figcaption>
</figure>

## Simulated future scenarios for the native hotspots

Focusing on the native subtropical hotspots allows us to better
understand the future trajectories of these sites of high conservation
value (**Fig. 6**). Total hotspot area was projected to remain broadly
stable under SSP1-2.6, SSP3-7.0 and SSP5-8.5 (mean change −1% to +9%)
and to more than double under the Subtropical scenario (+119%). However,
these apparently optimistic results mask substantial changes within the
present-day hotspots, which are the most relevant for relict ferns that
may persist on site but have limited colonization capacity. A large
fraction of the present-day hotspot cells was projected to lose the
hotspot status in all scenarios: 28% under the Subtropical scenario, 40%
under SSP1-2.6, and more than 75% under SSP3-7.0 and SSP5-8.5. At the
same time, the present-day hotspots were projected to become
climatically suitable for more invasive species, from 4.5 of nine
invasive species per cell in the present to about one additional species
under SSP1-2.6 and the Subtropical scenario (+1.2 and +1.3) and about
two under SSP3-7.0 and SSP5-8.5 (+2.1 and +2.3), an increase found in
all 11 model replicates in every scenario. These results were robust to
the choice of the hotspot threshold and to the exclusion of the species
with poorly validated models (**Appendix S3**). With thresholds from
five to eight native species, the loss of present-day hotspot cells
under SSP5-8.5 ranged from 60% to 97%, and the number of invasive
species increased in all scenarios and thresholds in at least 9 of the
11 replicates. Without the species with poorly validated models
(*Dryopteris corleyi*, *Euonymus japonicus* and *Ligustrum
ovalifolium*), the loss under SSP5-8.5 was 75%, and the number of
invasive species increased in all 11 replicates in every scenario.

<figure id="fig6">
<img src="../results/figures/fig6_hotspot_scenarios.png"
style="width:100.0%"
alt="Figure 6 Changes in the native hotspots in each scenario with respect to the present: (a) change in native hotspot area; (b) percentage of present-day native hotspot cells that are no longer hotspots; (c) change in the mean number of invasive species (out of nine) predicted in the cells that are native hotspots in the present, whether or not they remain native hotspots in each scenario. Bars show the mean of 11 model replicates and points show each replicate; changes were calculated within each replicate. Subtropical: SSP5-8.5 winter temperature with present-day summer precipitation." />
<figcaption aria-hidden="true"><strong>Figure 6</strong> Changes in the
native hotspots in each scenario with respect to the present: (a) change
in native hotspot area; (b) percentage of present-day native hotspot
cells that are no longer hotspots; (c) change in the mean number of
invasive species (out of nine) predicted in the cells that are native
hotspots in the present, whether or not they remain native hotspots in
each scenario. Bars show the mean of 11 model replicates and points show
each replicate; changes were calculated within each replicate.
Subtropical: SSP5-8.5 winter temperature with present-day summer
precipitation.</figcaption>
</figure>

# Discussion

Our results support the hypothesis that native subtropical hotspots in
the Iberian Atlantic region will be affected by climate change, mainly
through summer drying. The three predictions were met. Under the three
SSP scenarios, total hotspot area remained broadly stable, but hotspot
conditions moved across the landscape, so that 40–86% of the present-day
hotspot cells lost their hotspot status. At the same time, the
present-day hotspots became climatically suitable for one to two
additional invasive species, an increase found in all model replicates.
The Subtropical control scenario showed that the projected losses of
native ferns were caused by summer drying rather than by winter warming,
whereas the invasive species responded mainly to winter temperature and
were less sensitive to summer drying. Together, these results point to a
climatic convergence: the refugia that have sheltered relict subtropical
ferns are projected to become less suitable for them and more suitable
for subtropical invaders.

## Present-day subtropical refugia and their climatic filters

The current distribution of relict subtropical ferns in the Iberian
Atlantic region confirms their status as thermophilous elements confined
to humid refugia, consistent with previous studies identifying the
Cantabrian Coast as a critical enclave for the persistence of Tertiary
paleotaxa (Suárez-Santiago et al., 2024). The modeled hotspots coincide
with the areas traditionally recognized as refugia of this flora, i.e.,
the coastal fern ravines of Galicia, Asturias, Cantabria and the Basque
Country (Allorge & Allorge, 1941; Fernández Ordóñez et al., 2003;
González Martínez et al., 2021; Pérez Carro, 1991). Within the
predictors considered, the strong association with the precipitation of
the driest month and the minimum temperature of the coldest month is
consistent with the hypothesis that both summer water availability and
the absence of severe frosts constitute the fundamental environmental
filters limiting their current distribution (Ferreiro-Lera et al.,
2026): native hotspots were restricted to cells with mild winters
(minimum temperatures above about 4–5 °C) and humid summers (more than
about 40 mm in the driest month). The limited and discontinuous extent
of native hotspots (5.4% of the region) indicates the high fragmentation
and rarity of these relict communities, making them highly vulnerable to
anthropogenic disturbances and climate change. However, the persistence
of these paleotaxa in the region, despite more severe extinctions than
in Macaronesia (Góis-Marques et al., 2018), underscores the role of this
area as a unique continental reservoir of relict subtropical
biodiversity in Europe.

Our working list of invasive subtropical species includes taxa widely
recognized as transformers of forest ecosystems, notably *Trachycarpus
fortunei*, *Hedychium gardnerianum* and *Tradescantia fluminensis* (Fehr
et al., 2024; Kelly & Skipworth, 1984; Minden et al., 2010). Although
invasive subtropical species occupy a climatic space similar to that of
native relict taxa, and are limited by the same frost threshold, they
are less restricted by summer drought: their presence area penetrates
deeper into river valleys, and their hotspots, almost twice as extensive
as those of native species, extend along the warm and dry Atlantic coast
into northern Portugal, where native hotspots are almost absent. This
pattern suggests broader climatic niches or greater ecological
plasticity, allowing invasive species to tolerate drier summers than
most native relicts. In addition to climatic suitability, these coastal
sectors are also characterized by intense introduction pressure
associated with human activities, creating favorable conditions for
establishment and spread (Lázaro-Lobo et al., 2024; Lázaro-Lobo et al.,
2025). Together, these results suggest that the mild winters that
historically favored the persistence of relict subtropical flora also
favor subtropical invasive plants, whereas summer humidity is a filter
that mainly affects the native relicts.

## Summer drying as the main threat to native relict ferns

The contrast between the SSP5-8.5 and the Subtropical scenarios, which
differ only in summer precipitation, identifies summer drying as the
main driver of the projected changes for native ferns. The four native
species that lost area under SSP3-7.0 and SSP5-8.5 (*Dryopteris aemula*,
*Hymenophyllum tunbrigense*, *Thelypteris pozoi* and *Trichomanes
speciosum*) gained area when present-day summer precipitation was
maintained, and seven of the nine native species gained more area under
the Subtropical scenario than under SSP5-8.5. Consistently, summer
precipitation was the most important predictor only for these four fern
species. In contrast, winter temperature was the main predictor of all
invasive species, which gained area in all scenarios regardless of
summer precipitation. This agrees with the role of winter warming as the
main driver of the poleward expansion of tropical and subtropical
invasive plants (Osland et al., 2023). Thus, winter warming alone would
favor both groups, but summer drying separates them, reducing the
suitability of the refugia for hygrophilous natives with little effect
on the invaders.

This result has a historical analog. The emergence of the Mediterranean
climate, with its summer drought, filtered the paleotropical flora of
southern Europe during the late Cenozoic (Góis-Marques et al., 2018;
Honrado et al., 2001), and the relict hygrophilous ferns survived mainly
in the oceanic and rainy territories of western Iberia, whereas
xerophytic relicts persist in more continental, summer-dry areas
(Honrado et al., 2001). Conversely, these thermophilous elements may
have expanded in the region during the Holocene climatic optimum, under
conditions both warmer and rainier than today (Honrado et al., 2001), a
situation similar to our Subtropical scenario. The dependence of
subtropical relicts on atmospheric humidity has also been shown for
woody laurel-forest relicts in the Iberian Peninsula (Ferreiro-Lera et
al., 2026; Pulido et al., 2008). Notably, three of the four native
species listed in the Habitats Directive (*Culcita macrocarpa,
Dryopteris corleyi* and *Woodwardia radicans*) were projected to gain
area under all scenarios, whereas the fourth, *T. speciosum*, was among
the species most sensitive to summer drying. However, these gains may
involve shifts in distribution that relict species could only track if
they were able to colonize new sites.

## Shifting hotspots and increasing invasion of present-day refugia

Our future scenarios suggest a complex response of Atlantic subtropical
refugia to climate change. Under the three SSP scenarios, total hotspot
area remained broadly stable, indicating that the climatic conditions
supporting these refugia are not projected to disappear by the end of
the century. However, this apparent stability masks a substantial
turnover: hotspot conditions shift across the landscape, and most
present-day hotspot cells are projected to lose their hotspot status
under SSP3-7.0 and SSP5-8.5. Assuming that relict ferns depend on the
long-term stability of forest cover and have limited capacity to
colonize new sites, newly suitable areas are unlikely to compensate for
the losses within their present distribution. Under the Subtropical
scenario, by contrast, hotspot area more than doubled while losses were
smaller, confirming that warming without drying would mainly expand
rather than displace the refugia.

At the same time, the present-day hotspots were projected to become
climatically suitable for more invasive species under all scenarios. In
this sense, as the mean number of invasive species in present-day
refugia rises from 4.5 to 5.7–6.9 of nine, approaching the threshold
that defines invasive hotspots (seven of nine), these refugia may
effectively become invasion hotspots under climate change. Consequently,
present-day refugia are projected to function less as exclusive
reservoirs of relict biodiversity and increasingly as areas of climatic
convergence between native relicts and subtropical invaders. These
projections are consistent with observations of ongoing
laurophyllisation and invasive expansion in European forests (Fehr et
al., 2024). Protecting the present-day hotspots, limiting the spread of
invasive transformer species within them, and preserving humid coastal
forest microclimates should therefore become central priorities for the
conservation of European relict subtropical biodiversity.

## Limitations of our approach

This study has several limitations that should be considered when
interpreting the results. First, species distribution models describe
environmental suitability, not occupancy. They do not incorporate biotic
interactions or dispersal (Lázaro-Lobo et al., 2025), which differ
between spore-dispersed ferns, with severe constraints on establishment,
and invasive angiosperms dispersed by animals or humans. The projected
increase in the number of invasive species per hotspot cell is therefore
an increase in exposure to invasion, not realized invasion or
co-occurrence. Second, our species lists are not random samples.
Invasive species were selected for their present-day overlap with the
native presence area and their association with forests, which is the
operationalization of our research question, namely which subtropical
invaders could threaten these refugia; consequently, the most
informative results are the projected changes rather than the
present-day overlap. Native elements were restricted to ferns, excluding
woody paleotaxa such as *Prunus lusitanica*, *Laurus nobilis* or
*Rhododendron ponticum* subsp. *baeticum* (Ferreiro-Lera et al., 2026;
Honrado et al., 2001). The two groups therefore also differ
taxonomically, and the dependence of ferns on free water for gametophyte
fertilization may contribute to their sensitivity to summer drying.
Third, some relevant environmental factors could not be modeled.
Relative humidity, vapor pressure deficit and cloud cover lack future
projections, and summer temperature was excluded because its future
values largely exceed the present-day range of the region. Summer
warming would add drought stress, so the projected effects of drying may
be conservative, whereas fog interception could partly compensate them.
Likewise, the 1-km resolution cannot capture the microclimates of
ravines (Ferreiro-Lera et al., 2026), but microclimatic layers with
future projections are not available for the region, and the precision
of herbarium records would not support a finer resolution. Models were
calibrated within the study region, whereas both native and invasive
species also occur in warmer regions (Macaronesia and their native
ranges, respectively); this niche truncation may underestimate their
future suitability under warmer conditions. Land-use change, such as the
replacement of native forests by plantations, was not considered.
Finally, invasive species relied mostly on *iNaturalist* observations,
which are biased toward roads, urban margins and coastal areas, also the
main areas of introduction of ornamental invaders; more herbarium
records of invasive species would help to separate sampling bias from
true distribution.

## Conclusions

Our results suggest a pattern whereby climate change transforms refugial
systems without necessarily eliminating them. Subtropical hotspots in
the Iberian Atlantic region are projected to keep a similar extent but
to shift across the landscape, so that many present-day refugia cease to
be hotspots for relict ferns, mainly because of summer drying, while
becoming climatically suitable for more subtropical invaders. The mild
winters that enabled the long-term persistence of Tertiary relict flora
also favor subtropical invaders, and summer drying, a climatic filter
that contributed to eliminating much of this flora in the past, may
again reduce its refugia. Rather than driving native relicts and
invasive subtropical species apart, climate change is likely to bring
them into climatic convergence within present-day refugia. Beyond their
conservation value, Atlantic subtropical hotspots should be regarded as
sentinel systems of global change, where the ongoing subtropicalization
of temperate ecosystems can be monitored now and in the future. The
transformation of refugia into areas of climatic convergence may
represent a widespread consequence of climate change across temperate
regions undergoing subtropicalization.

# Acknowledgements

No fieldwork permits were required for this study.

# Supporting Information

**Appendix S1.** Selection of the environmental predictor variables:
candidate variables and pre-processing of the soil layers, pairwise
correlations, principal component analysis, extent of extrapolation of
the future values of each candidate, and reasons for the selection or
exclusion of each variable.

**Appendix S2.** Species distribution models: occurrence records and
grid cells with presence of each species, predicted presence maps of
each species in the present and future scenarios, spatial block
cross-validation performance of Random Forest and Generalized Boosted
Models, presence/absence cutoffs, variable contributions, extrapolation
in the future scenarios, and response curves.

**Appendix S3.** Definition and analysis of the native hotspots:
distribution of native species richness and selection of the hotspot
threshold, hotspot metrics in each scenario, extrapolation within the
hotspots, and sensitivity of the results to the hotspot threshold and to
the exclusion of the species with poorly validated models.

# Data availability statement

Original datasets and R code for analysis can be accessed at Zenodo:
[**https://doi.org/10.5281/zenodo.20560961**](https://doi.org/10.5281/zenodo.20560961).

# Author contributions

Jorge Casado-Valledor: data curation, formal analysis, investigation,
visualization, writing – original draft, writing – review & editing;
Adrián Lázaro-Lobo: conceptualization, funding acquisition, methodology,
supervision, writing – review & editing; Víctor González-García:
conceptualization, methodology, supervision, writing – review & editing;
Eduardo Fernández-Pascual: conceptualization, data curation, formal
analysis, funding acquisition, methodology, supervision, visualization,
writing – original draft, writing – review & editing.

# Funding

Project *SeedAnthropic* \[PID2024-156390NB-I00\] funded by MICIU/ AEI /
10.13039/501100011033/ FEDER, EU. Grant *Laboratorio de Vegetación y
Biodiversidad* \[IDE/2024/000720\] funded by Principality of
Asturias-Sekuens-EU-FEDER. Grant *Fomento de las vocaciones científicas
en estudiantes universitarios de Máster* \[IDE/2025/000808\] funded by
Principality of Asturias-Sekuens. Grant Severo Ochoa \[PA-22-BP21-098\]
funded by Principality of Asturias.

# Declaration of interest statement

The authors declare no conflict of interest.

# References

<div class="refs">

Allorge, V., & Allorge, P. (1941). Les ravins à Fougères de la corniche
vasco-cantabrique. *Bulletin De La Societe Botanique De France, 88*(1),
92-111. doi:<https://doi.org/10.1080/00378941.1941.10834216>

Allouche, O., Tsoar, A., & Kadmon, R. (2006). Assessing the accuracy of
species distribution models: prevalence, kappa and the true skill
statistic (TSS). *Journal of Applied Ecology, 43*(6), 1223-1232.
doi:<https://doi.org/10.1111/j.1365-2664.2006.01214.x>

Barbet-Massin, M., Jiguet, F., Albert, C. H., & Thuiller, W. (2012).
Selecting pseudo-absences for species distribution models: how, where
and how many? *Methods in Ecology and Evolution, 3*(2), 327-338.
doi:<https://doi.org/10.1111/j.2041-210X.2011.00172.x>

Ben-Menni Schuler, S., Hamza, H., Blanca, G., Romero-Garcia, A. T., &
Suarez-Santiago, V. N. (2022). Phylogeographical analyses of a relict
fern of palaeotropical flora (*Vandenboschia speciosa*): distribution
and diversity model in relation to the geological and climate events of
the late Miocene and early Pliocene. *Plants-Basel, 11*(7).
doi:<https://doi.org/10.3390/plants11070839>

Breiman, L. (2001). Random Forests. *Machine Learning, 45*(1), 5-32.
doi:<https://doi.org/10.1023/A:1010933404324>

Brun, P., Zimmermann, N. E., Hari, C., Pellissier, L., & Karger, D. N.
(2022). Global climate-related predictors at kilometer resolution for
the past and future. *Earth System Science Data, 14*(12), 5573-5603.
doi:<https://doi.org/10.5194/essd-14-5573-2022>

Buras, A., & Menzel, A. (2019). Projecting tree species composition
changes of European forests for 2061–2090 under RCP 4.5 and RCP 8.5
scenarios. *Frontiers in Plant Science, 9*, 1986.
doi:<https://doi.org/10.3389/fpls.2018.01986>

Dyderski, M. K., Paź-Dyderska, S., Jagodziński, A. M., & Puchałka, R.
(2025). Shifts in native tree species distributions in Europe under
climate change. *Journal of Environmental Management, 373*, 123504.
doi:<https://doi.org/10.1016/j.jenvman.2024.123504>

Elith, J., Kearney, M., & Phillips, S. (2010). The art of modelling
range-shifting species. *Methods in Ecology and Evolution, 1*(4),
330-342. doi:<https://doi.org/10.1111/j.2041-210X.2010.00036.x>

Fehr, V., Conedera, M., Fratte, M. D., Cerabolini, B., Benedetti, C.,
Buitenwerf, R., . . . Pezzatti, G. B. (2024). The alien Chinese windmill
palm (*Trachycarpus fortunei*) impacts forest vegetation and
regeneration on the southern slope of the European Alps. *Applied
Vegetation Science, 27*(1), e12765.
doi:<https://doi.org/10.1111/avsc.12765>

Fernández-Palacios, J. M., de Nascimento, L., Otto, R., Delgado, J. D.,
García-del-Rey, E., Arévalo, J. R., & Whittaker, R. J. (2011). A
reconstruction of Palaeo-Macaronesia, with particular reference to the
long-term biogeography of the Atlantic island laurel forests. *Journal
of Biogeography, 38*(2), 226-246.
doi:<https://doi.org/10.1111/j.1365-2699.2010.02427.x>

Fernández-Pascual, E., González-García, V., Ivesdal, G., Lázaro-Lobo,
A., & Jiménez-Alfaro, B. (2025). Classification and characterization of
anthropogenic plant communities in the northwestern Iberian Peninsula.
*Applied Vegetation Science, 28*, e70010.
doi:<https://doi.org/10.1111/avsc.70010>

Fernández Ordóñez, M. C., Díaz González, T. E., & Collado Prieto, M. Á.
(2003). Evaluación de la biodiversidad briopteridofítica de la cuenca
del río de Nueva (Llanes, Asturias, N Península Ibérica): bases para su
protección y conservación. *Acta Botanica Barcinonensia, 49*, 191-208.
doi:<https://raco.cat/index.php/ActaBotanica/article/view/59848>

Ferreiro-Lera, G.-B., Raposo, M., Meireles, C., Pinto-Gomes, C. J.,
Penas, Á., & del Río, S. (2026). The future of the past: how fog and
humidity modulate the climate vulnerability of Iberian laurissilva
relict *Prunus lusitanica* L. *Journal of Environmental Management,
405*, 129693. doi:<https://doi.org/10.1016/j.jenvman.2026.129693>

Friedman, J. H. (2001). Greedy function approximation: a gradient
boosting machine. *The Annals of Statistics, 29*(5), 1189-1232.
doi:<https://doi.org/10.1214/aos/1013203451>

GBIF.org. (2026). *GBIF Occurrence Download.
<https://doi.org/10.15468/dl.7jrcdr>*.

Gholizadeh, H., Naqinezhad, A., & Chytrý, M. (2020). Classification of
the Hyrcanian forest vegetation, Northern Iran. *Applied Vegetation
Science, 23*(1), 107-126. doi:<https://doi.org/10.1111/avsc.12469>

Góis-Marques, C. A., Madeira, J., & de Sequeira, M. M. (2018). Inventory
and review of the Mio–Pleistocene São Jorge flora (Madeira Island,
Portugal): palaeoecological and biogeographical implications. *Journal
of Systematic Palaeontology, 16*(2), 159-177.
doi:<https://doi.org/10.1080/14772019.2017.1282991>

González-García, V., Bonari, G., Fernández-Pascual, E., Lázaro-Lobo, A.,
Roces-Díaz, J. V., & Jiménez-Alfaro, B. (2026). Diversity, distribution
and postglacial history of native *Pinus sylvestris* forests in the
Iberian Peninsula. *Journal of Biogeography, 53*(4), e70212.
doi:<https://doi.org/10.1111/jbi.70212>

González-García, V., Fernández-Pascual, E., Font, X., & Jiménez-Alfaro,
B. (2024). Forest habitat diversity in the Cantabrian Mixed Forests
ecoregion (NW Iberian Peninsula), a climatic refugium in western Europe.
*Applied Vegetation Science, 27*(3), e12793.
doi:<https://doi.org/10.1111/avsc.12793>

González Martínez, X. I., Boullón Agrelo, C., & Calvo Vázquez, J.
(2021). Contribución al conocimiento de la pteridoflora de Galicia (NW
Península Ibérica). *Botanica complutensis, 45*, e72929.
doi:<https://doi.org/10.5209/bocm.72929>

Govaerts, R., Nic Lughadha, E., Black, N., Turner, R., & Paton, A.
(2021). The World Checklist of Vascular Plants, a continuously updated
resource for exploring global plant diversity. *Scientific Data, 8*(1),
215. doi:<https://doi.org/10.1038/s41597-021-00997-6>

Guéguen, M., Blancheteau, H., Lemaire-Patin, R., & Thuiller, W. (2026).
’biomod2' – extending presence–absence species distribution models to
multiple data types. *Ecography, 2026*(9), e08588.
doi:<https://doi.org/10.1002/ecog.08588>

Hijmans, R. J. (2025). terra: Spatial Data Analysis. R package version
1.8-50. Retrieved from <https://CRAN.R-project.org/package=terra>

Honrado, J. J., Aguiar, C., Caldas, F. B., da Silva, R. A., & Capelo, J.
H. (2001). Paleoclimatic relicts and climatic disjunctions in the flora
of Northern Portugal. *Estudos do Quaternário Quaternary Studies, 4*,
49-60. doi:<https://doi.org/10.30893/eq.v0i4.39>

Karger, D. N., Conrad, O., Böhner, J., Kawohl, T., Kreft, H.,
Soria-Auza, R. W., . . . Kessler, M. (2017). Climatologies at high
resolution for the Earth’s land surface areas. *Scientific Data, 4*(1),
170122. doi:<https://doi.org/10.1038/sdata.2017.122>

Kelly, D., & Skipworth, J. P. (1984). *Tradescantia fluminensis* in a
Manawatu (New Zealand) forest: I. Growth and effects on regeneration.
*New Zealand Journal of Botany, 22*(3), 393-397.
doi:<https://doi.org/10.1080/0028825X.1984.10425270>

Körner, C. (2013). Vegetation of the Earth. In A. Bresinsky, C. Körner,
J. Kadereit, G. Neuhaus, & U. Sonnewald (Eds.), *Strasburger’s Plant
Sciences including Prokaryotes and Fungi* (pp. 1217-1262). New York:
Springer.

Lange, S. (2019). Trend-preserving bias adjustment and statistical
downscaling with ISIMIP3BASD (v1.0). *Geoscientific Model Development,
12*(7), 3055-3070. doi:<https://doi.org/10.5194/gmd-12-3055-2019>

Lázaro-Lobo, A., Campos, J. A., Díaz González, T. E., Fernández-Pascual,
E., González-García, V., Marchante, H., . . . Jiménez-Alfaro, B. (2024).
An ecoregion-based approach to evaluate invasive species pools.
*Neobiota, 96*, 105-128.
doi:<https://doi.org/10.3897/neobiota.96.116105>

Lázaro-Lobo, A., Wessely, J., Essl, F., Moser, D., & Jiménez-Alfaro, B.
(2025). Combining hierarchical distribution models with dispersal
simulations to predict the spread of invasive plant species. *Global
Ecology and Biogeography, 34*(3), e70026.
doi:<https://doi.org/10.1111/geb.70026>

Milne, R. I., & Abbott, R. J. (2002). The origin and evolution of
tertiary relict floras. *Advances in Botanical Research, 38*, 281-314.
doi:<https://doi.org/10.1016/S0065-2296(02)38033-9>

Minden, V., Jacobi, J. D., Porembski, S., & Boehmer, H. J. (2010).
Effects of invasive alien kahili ginger (*Hedychium gardnerianum*) on
native plant species regeneration in a Hawaiian rainforest. *Applied
Vegetation Science, 13*(1), 5-14.
doi:<https://doi.org/10.1111/j.1654-109X.2009.01056.x>

Novák, P., Kalníková, V., Taraška, V., Memiadze, N., & Kharazishvili, D.
(2025). Ravine forests in Colchis (Georgia) – Azonal forests in a
Tertiary relict flora hotspot. *Vegetation Classification and Survey,
6*. doi:<https://doi.org/10.3897/vcs.154417>

Olson, D. M., Dinerstein, E., Wikramanayake, E. D., Burgess, N. D.,
Powell, G. V., Underwood, E. C., . . . Morrison, J. C. (2001).
Terrestrial ecoregions of the world: a new map of life on earth: a new
global map of terrestrial ecoregions provides an innovative tool for
conserving biodiversity. *Bioscience, 51*(11), 933-938.
<doi:%5Bhttps://doi.org/10.1641/0006-3568(2001)051%5B0933:TEOTWA%5D2.0.CO;2>\](<https://doi.org/10.1641/0006-3568(2001)051%5b0933:TEOTWA%5d2.0.CO;2>)

Osland, M. J., Chivoiu, B., Feher, L. C., Dale, L. L., Lieurance, D.,
Daniel, W. M., & Spencer, J. E. (2023). Plant migration due to winter
climate change: range expansion of tropical invasive plants in response
to warming winters. *Biological Invasions, 25*(9), 2813-2830.
doi:<https://doi.org/10.1007/s10530-023-03075-7>

Pebesma, E. (2018). Simple features for R: standardized support for
spatial vector data. *The R Journal, 10*, 439-446.
doi:<https://doi.org/10.32614/RJ-2018-009>

Pérez Carro, F. J. (1991). *Flora pteridofítica de la Cordillera
Cantábrica y sus estribaciones.* (PhD thesis), University of León, León,
Spain.

Poggio, L., de Sousa, L. M., Batjes, N. H., Heuvelink, G. B. M., Kempen,
B., Ribeiro, E., & Rossiter, D. (2021). SoilGrids 2.0: producing soil
information for the globe with quantified spatial uncertainty. *SOIL,
7*(1), 217-240. doi:<https://doi.org/10.5194/soil-7-217-2021>

POWO. (2026). Plants of the World Online. Facilitated by the Royal
Botanic Gardens, Kew. Published on the Internet;
<http://www.plantsoftheworldonline.org/> Retrieved February 2026.

Pradhan, K., Ettinger, A. K., Case, M. J., & Hille Ris Lambers, J.
(2023). Applying climate change refugia to forest management and
old-growth restoration. *Global Change Biology, 29*(13), 3692-3706.
doi:<https://doi.org/10.1111/gcb.16714>

Pulido, F., Valladares, F., Calleja, J. A., Moreno, G., &
González-Bornay, G. (2008). Tertiary relict trees in a Mediterranean
climate: abiotic constraints on the persistence of *Prunus lusitanica*
at the eroding edge of its range. *Journal of Biogeography, 35*(8),
1425-1435. doi:<https://doi.org/10.1111/j.1365-2699.2008.01898.x>

R Core Team. (2025). R: a language and environment for statistical
computing. Version 4.5.0.

Rivas-Martínez, S., Penas Merino, Á., Díaz González, T. E., Cantó, P.,
Del Río, S., Costa, J. C., . . . Molero, J. (2017). Biogeographic units
of the Iberian Peninsula and Balearic Islands to district level. A
concise synopsis. In J. Loidi (Ed.), *The Vegetation of the Iberian
Peninsula* (pp. 131-188): Springer.

Roberts, D. R., Bahn, V., Ciuti, S., Boyce, M. S., Elith, J.,
Guillera-Arroita, G., . . . Dormann, C. F. (2017). Cross-validation
strategies for data with temporal, spatial, hierarchical, or
phylogenetic structure. *Ecography, 40*(8), 913-929.
doi:<https://doi.org/10.1111/ecog.02881>

Santos, G., Fernández-Mazuecos, M., Krause, C., Molino, S.,
Roth-Nebelsick, A., Thiv, M., & Mairal, M. (2026). The legacy of the
paleotropical flora belt: extreme continental vicariance and island
refugia in Woodwardioid ferns. *Molecular Phylogenetics and Evolution,
219*, 108551. doi:<https://doi.org/10.1016/j.ympev.2026.108551>

Suárez-Santiago, V. N., Provan, J., Romero-García, A. T., & Ben-Menni
Schuler, S. (2024). Genetic diversity and phylogeography of the relict
tree fern *Culcita macrocarpa*: influence of clonality and breeding
system on genetic variation. *Plants-Basel, 13*(12).
doi:<https://doi.org/10.3390/plants13121587>

Valavi, R., Elith, J., Lahoz-Monfort, J. J., & Guillera-Arroita, G.
(2019). blockCV: an R package for generating spatially or
environmentally separated folds for k-fold cross-validation of species
distribution models. *Methods in Ecology and Evolution, 10*(2), 225-232.
doi:<https://doi.org/10.1111/2041-210X.13107>

Valavi, R., Guillera-Arroita, G., Lahoz-Monfort, J. J., & Elith, J.
(2022). Predictive performance of presence-only species distribution
models: a benchmark study with reproducible code. *Ecological
Monographs, 92*(1), e01486. doi:<https://doi.org/10.1002/ecm.1486>

Wickham, H., Averick, M., Bryan, J., Chang, W., McGowan, L., François,
R., . . . Hester, J. (2019). Welcome to the Tidyverse. *Journal of Open
Source Software, 4*(43), 1686. doi:<https://doi.org/10.21105/joss.01686>

</div>
