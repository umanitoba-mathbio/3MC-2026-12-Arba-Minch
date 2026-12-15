---
layout: default
---

# Mathematical Modeling, Machine Learning, and Optimal Control Frameworks for Mitigating Soil Acidity Impacts on Barley (*Hordeum vulgare* L.) Production in Ethiopia

## Proposers

| Name | Shetie Gatew |
| :--- | :--- |
| **Role / Title** | Associate Professor of Earth and Environmental Sciences |
| **Affiliation** | AMU |
| **Contact** | Email: `shetie.gatew@amu.edu.et`; Cell: `+251904852420` |

| Name | Semeneh Hunachew |
| :--- | :--- |
| **Role / Title** | Assistant Professor of Operations Research |
| **Affiliation** | AMU |

| Name | Eyaya Fekadie |
| :--- | :--- |
| **Role / Title** | Assistant Professor of Computational Mathematics |
| **Affiliation** | AMU |

| Name | Teshome Bayileyegn |
| :--- | :--- |
| **Role / Title** | Assistant Professor of Computational Mathematics |
| **Affiliation** | AMU |

| Name | Yibekal Wale |
| :--- | :--- |
| **Role / Title** | Assistant Professor of Mathematical Modelling |
| **Affiliation** | UOG |

## Participants

- **Leader:** Dr Fikra Shiferaw
- Dr Eyaya Fekadie Anley, Arba Minch University, Ethiopia ([eyaya.fekadie@amu.edu.et](mailto:eyaya.fekadie@amu.edu.et))
- Mrs FANKEP Sylviane, University of Yaoundé 1, Cameroon ([fankep@gmail.com](mailto:fankep@gmail.com))
- Mr Muhammad Shafii Abubakar, Sefako Makgatho Health Sciences University, South Africa ([habubaqar@gmail.com](mailto:habubaqar@gmail.com))
- Dance Yilima, Arba Minch University, Ethiopia
- Banchiwosen Berhena, Arba Minch University, Ethiopia

## Background and Motivation

Soil acidity has emerged as one of the most pressing agricultural challenges in the highlands of South Ethiopia, where it significantly undermines crop productivity and food security (Agegnehu et al., 2019). Recent studies estimate that more than 44% of Ethiopia’s farmland is affected by soil acidity, with the highland regions being the most severely impacted (Fageria & Baligar, 2008; Tirfessa et al., 2017). This widespread problem is largely attributed to natural weathering of parent materials, continuous cropping without adequate nutrient replenishment, and the misuse of fertilizers, particularly ammonium-based inputs that exacerbate soil acidification over time (Tirfessa et al., 2020).

The consequences of soil acidity are profound. Acidic soils often lead to aluminum and manganese toxicity, which damages root systems and restricts plant growth (Kochian et al., 2015). In addition, acidity causes phosphorus fixation, making this essential nutrient unavailable to crops despite its presence in the soil (Lewoyehu et al., 2018). These chemical imbalances result in a marked decline in soil fertility, reduced nutrient uptake, and ultimately, substantial yield losses (Agegnehu et al., 2019). Crops such as barley (*Hordeum vulgare*) and wheat (*Triticum aestivum*) are particularly vulnerable to acidic soil (Tirfessa et al., 2017).

Given the scale of the problem, soil acidity is not merely a localized agronomic issue but a national food security concern. Addressing it requires integrated approaches that combine lime application, phosphorus supplementation, and crop selection strategies tailored to the specific conditions of the South Ethiopian highlands (Tirfessa et al., 2020).

Barley (*Hordeum vulgare* L.) is among the oldest domesticated cereal crops and remains a cornerstone of food, feed, and brewing industries worldwide. In the South Ethiopian highlands, barley holds particular importance for rural livelihoods, yet it is highly vulnerable to soil acidity, which severely reduces yields unless mitigated through lime and phosphorus amendments (Tirfessa et al., 2017). Despite its strategic role in buffering rural communities against climate shocks, barley faces a severe abiotic constraint mainly widespread soil acidity.

Soil acidity affects more than 44% of Ethiopia’s arable land, with the problem concentrated in high-rainfall highland zones such as Sidama, Central Ethiopia, Southwest Ethiopia, South Ethiopia, and parts of Oromia (Agegnehu et al., 2019). The mechanisms driving this degradation include intense leaching of basic cations (Ca²⁺, Mg²⁺, K⁺), continuous cropping without nutrient replenishment, and heavy reliance on acid-forming nitrogen fertilizers, all of which lower topsoil pH below 5.5 (Tirfessa et al., 2020).

For barley, the consequences are particularly severe. Soluble aluminum (Al³⁺) accumulates to toxic levels, inhibiting root tip cell division and resulting in stunted, brittle root networks (Kochian et al., 2015). Furthermore, low pH conditions promote phosphorus fixation, locking essential nutrients into insoluble complexes and reducing their availability to plants (Lewoyehu et al., 2018). These processes collectively lead to significant yield losses, threatening both household food security and national grain supply.

To address these challenges, integrating mathematical modeling, machine learning algorithms, and optimal control frameworks such as Model Predictive Control (MPC) offers a promising pathway. These approaches can quantify soil–root interactions, predict yield losses under varying acidity conditions, and determine cost-effective liming and manure application schedules tailored to Ethiopian smallholder systems. Such innovations would not only enhance barley productivity but also strengthen resilience against soil degradation in the highlands.

## Key Research Questions

1. **Soil-Plant Dynamic Coupling:** How do soil pH variations, soluble aluminum toxicity, and phosphorus fixation dynamically govern barley root architecture and grain biomass accumulation across successive cropping cycles in the South Ethiopian highlands? Understanding these interactions is critical for modeling how acidity stress alters root morphology, nutrient uptake, and ultimately yield stability.
2. **Machine Learning Yield & Stress Prediction:** How can a Model Predictive Control (MPC) framework determine the optimal split-application rates of agricultural lime and organic manure to neutralize soil acidity while minimizing input costs for resource-constrained smallholders? This approach would balance soil chemistry restoration with economic feasibility.
3. **Optimal Control of Amelioration:** How can a Model Predictive Control (MPC) framework determine the optimal split-application rates of agricultural lime and organic manure to neutralize soil acidity while minimizing input costs for resource-constrained smallholders? This approach would balance soil chemistry restoration with economic feasibility.
4. **Data Integration under Uncertainty:** How can Physics-Informed Neural Networks (PINNs) calibrate long-term soil acidification parameters using sparse field survey data collected across diverse highland agro-ecological zones? By embedding physical soil–plant processes into machine learning models, PINNs can improve robustness and generalizability of predictions under uncertain data conditions.

## Modelling and Methodological Approach

| Research Theme | Machine Learning & Modeling Approach | Predictive Control Strategy |
| :--- | :--- | :--- |
| Theme 1: Soil Chemistry & Barley Root Growth Dynamics | Coupled differential models tracking soil pH, soluble aluminum (Al³⁺) concentration, phosphorus availability, and barley root length density, parameterized using Physics-Informed Neural Networks (PINNs). | State-feedback tracking ensuring soil pH remains above critical toxicity thresholds throughout the vegetative and reproductive growth phase |
| Theme 2: Allometric grain and biomass yield prediction | Ensemble machine learning (XGBoost/Random Forest) trained on morpho-allometric measurements (e.g., plant height, tiller number, spike length) and soil parameters to forecast barley grain yield and biomass | Dynamic programming optimizing the time of organic manure/ inorganic fertilizer application during key growth stages (tillering, stem elongation, grain filling) to maximize yield. |
| Theme 3: Optimal Amelioration Control for acidic soil | Multimodal data fusion combining soil sensor telemetry, historical rainfall logs, and liming history to model multi-year soil buffering capacities and re-acidification trends in highland soil. | Receding-Horizon Model Predictive Control (MPC) solving an optimal control problem to calculate multi-year lime and soil amendment does under smallholder budget and resource constraint |

*Table 1: Overview of research modules, modeling techniques, and control strategies.*

## Expected Outcomes and Impact

- **Precision Soil Amelioration Tool:** Development of an automated decision-support system that provides extension agents and smallholders with field-specific lime and manure dosage recommendations, calibrated to local soil pH levels and barley’s nutrient requirements.
- **Predictive Grain Yield Model:** A machine learning–based model capable of forecasting barley yield reductions under soil acidity stress, using early soil testing data, sensor inputs, and plant growth parameters. This enables timely interventions before irreversible stunting occurs.
- **Restoration of Barley Productivity:** Improved soil pH levels across demonstration plots in the South Ethiopian highlands, leading to stronger root establishment, enhanced nutrient uptake, faster plant maturity, and higher grain yields.
- **Capacity Building in Precision Agriculture:** Strengthening interdisciplinary research capacity by integrating soil science, computational modeling, and control theory within Ethiopian universities and agricultural research institutes. This fosters innovation in precision agriculture and equips local experts with advanced tools for sustainable crop management.

## References

1. Agegnehu, G., Nelson, P. N., & Bird, M. I. (2019). Crop yield, plant nutrient uptake and soil physicochemical properties under organic soil amendments and nitrogen fertilization. *Soil and Tillage Research*, 186, 120–130. DOI: 10.1016/j.still.2018.10.002 (doi.org in Bing)
2. Fageria, N. K., & Baligar, V. C. (2008). Ameliorating soil acidity of tropical Oxisols by liming for sustainable crop production. *Advances in Agronomy*, 99, 345–399. DOI: 10.1016/S0065-2113(08)00407-0 (doi.org in Bing)
3. Kochian, L. V., Piñeros, M. A., & Hoekenga, O. A. (2015). The physiology, genetics and molecular biology of plant aluminum resistance and toxicity. *Plant and Soil*, 274(1–2), 175–195. DOI: 10.1007/s11104-004-1158-7 (doi.org in Bing)
4. Lewoyehu, M., Kohira, Y., Addisu, S., Gezahegn, A., Wutisirirattanachai, T., Fentie, D., & Sato, S. (2026). Phosphorus fraction transformation and soil acidity mitigation through integration of water hyacinth biochar with organic and synthetic phosphorus sources in acidic soil. *Frontiers in Environmental Science*, 13, Article 1742046. DOI: 10.3389/fenvs.2025.1742046
5. Tirfessa, D., Baudron, F., Schut, A. G. T., Silva, J. V., Sida, T. S., Gameda, S., & Giller, K. E. (2026). Soil acidity in Ethiopia: Its causes, extent and management. *Geoderma Regional*, 45, e01092. DOI: 10.1016/j.geodrs. 2026.e01092 (doi.org in Bing)

---

[Back to main page](../)
