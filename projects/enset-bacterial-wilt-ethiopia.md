---
layout: default
---

# Integrated Dynamical Modeling, Machine Learning, and Optimal Control Frameworks for Eradicating Enset Bacterial Wilt (*Xanthomonas vasicola* pv. *musacearum*) in Southern Ethiopia

## Proposers

| Name | Dr. Yibekal Walle, Ph.D. |
| :--- | :--- |
| **Role / Title** | Principal Investigator (PI) — Mathematical Epidemiology, Optimal Control & Spatial Epidemiology |
| **Affiliation** | University of Gondar |
| **Contact** | `yibekalw@gmail.com` |

| Name | Dr. Shitie G., Ph.D. |
| :--- | :--- |
| **Role / Title** | Co-PI (Phytopathology) — Zoologist |
| **Affiliation** | Arba Minch University, Department of Biology |
| **Contact** | `shitie.g@amu.edu.et` |

| Name | Dr. Eyaya F., Ph.D. |
| :--- | :--- |
| **Role / Title** | Co-PI (Computation) — PINNs, Deep Vision, Spatial Analytics & Computation |
| **Affiliation** | Dept. of Mathematics, Arba Minch Univ. |
| **Contact** | `eyaya.f@amu.edu.et` |

| Name | Dr. Teshome B., PhD. |
| :--- | :--- |
| **Role / Title** | Co-Investigator (GIS) — Machine Learning, Agro-GIS Mapping & Numerical Computation |
| **Affiliation** | Dept. of Mathematics, Arba Minch Univ. |
| **Contact** | `teshome.b@amu.edu.et` |

| Name | Dr. Simeneh H., PhD. |
| :--- | :--- |
| **Role / Title** | Co-Investigator (Extension) — Machine Learning, Optimal Control & Operations Research |
| **Affiliation** | Dept. of Mathematics, Arba Minch Univ. |
| **Contact** | `simeneh.h@amu.edu.et` |

## Participants

- **Leader:** Dr Yibekal Wale, University of Gondar, Ethiopia ([yibekalw@gmail.com](mailto:yibekalw@gmail.com))
- Ms Lesego Masilela, Sefako Makgatho Health Sciences University, South Africa ([lesego05masilela@gmail.com](mailto:lesego05masilela@gmail.com))
- Beddagab Habtewold, Arba Minch University, Ethiopia
- Aynalem Girma, Arba Minch University, Ethiopia
- Tariku Tesfaye, Arba Minch University, Ethiopia

## Background and Motivation

**Focus Domain:** Enset Bacterial Wilt (EBW) Phytosanitary Dynamics & Control

Enset (*Ensete ventricosum*), known as the “tree against hunger,” serves as the primary multi-year food security staple for over 20 million people across the southern and southwestern highlands of Ethiopia (Egziabher et al., 2020, Blomme et al., 2017, Gebre et al., 2021). Unlike annual cereal crops, enset provides exceptional drought resilience and high starch accumulation in its pseudostem and corm. Key derived starch foods—*Kocho*, *Bulla*, and *Amicho*—anchor the regional economy, rural nutrition, and socio-cultural heritage of Sidama, Wolaita, Gurage, Hadiya, Gamo, and Kefficho communities (Meta et al., 2022).

Despite its resilience, enset production is severely threatened by **Enset Bacterial Wilt (EBW)**, caused by *Xanthomonas vasicola* pv. *musacearum* (Xvm). EBW causes complete vascular decay, resulting in up to 100% crop mortality on infected farms (Wolde et al., 2016; Haile et al., 2020). Transmission occurs through multiple complex pathways:

- **Mechanical Tool Transmission:** Unsterilized harvesting tools (*machetes/kaba*) transfer bacterial slime directly between plant vascular systems during leaf pruning and corm harvesting.
- **Insect Vector & Wildlife Transmission:** Floral sap-feeding insects and free-roaming livestock spread bacterial inoculum across neighboring fields.
- **Subterranean Soil Inoculum & Sucker Trade:** Residual bacterial loads persist in soil water reservoirs, while inter-farm trading of latently infected suckers propagates long-distance epidemics (Uwamahoro et al., 2023).

Because enset requires 4 to 7 years to mature, reactive plant uprooting inflicts severe, multi-year food insecurity. Current agricultural extension services lack predictive models to forecast spatial transmission and optimize resource-constrained phytosanitary interventions.

## Key Research Questions

This project addresses four critical scientific and operational questions focused exclusively on EBW containment:

1. **Epidemiological Dynamics & Thresholds:** How can multi-pathway EBW transmission (tools, insect vectors, soil inoculum, and sucker trade) be modeled conceptually and dynamically to determine critical epidemiological eradication thresholds?
2. **Physics-Informed Machine Learning (PINN):** How can sparse field survey data from rural Ethiopian smallholders be integrated into Physics-Informed Neural Networks to estimate latent disease states and parameterize local spatial transmission?
3. **Optimal Control Strategy:** How can Pontryagin’s Maximum Principle and Receding-Horizon Model Predictive Control (MPC) formulate dynamic, cost-effective tool sanitation and plant rogueing schedules under strict smallholder labor limits?
4. **Extension Deployment Feasibility:** How can complex mathematical control trajectories be translated into accessible, practical decision-support guidelines for regional agricultural extension workers?

## Modelling and Methodological Approach

### Conceptual Multi-Pathway Epidemiological Model

Instead of relying on isolated statistical correlations, we conceptualize EBW epidemic progression through a holistic non-linear compartmental system. The host plant population is partitioned into distinct epidemiological states:

- **Susceptible Plants (*S*):** Healthy enset stands vulnerable to bacterial infection via infected tools, vector contact, or soil bacterial reservoirs.
- **Latent/Exposed Plants (*E*):** Plants carrying internal bacterial vascular colonization without showing visible foliar symptoms (incubation phase).
- **Symptomatic/Infectious Plants (*I*):** Plants exhibiting yellowing, bacterial ooze, and vascular decay, actively shedding inoculum into tools, vectors, and soil.
- **Rouged/Removed Plants (*R*):** Infected plants systematically identified, uprooted, and buried/burned under control interventions.

Complementing host plant dynamics, the model continuously tracks three crucial environmental transmission reservoirs:

1. **Tool Contamination Level (*W*):** The proportion of active farming tools carrying viable bacterial slime.
2. **Insect Vector Density (*V*):** Population dynamics of floral-feeding vectors transferring inoculum between flowering pseudostems.
3. **Soil Bacterial Inoculum (*B*):** Residual bacterial persistence in field soil following plant uprooting or tissue decay.

### Physics-Informed Machine Learning & Parameter Estimation

To overcome data sparsity in rural Ethiopian smallholder settings, we combine field data with Physics-Informed Neural Networks (PINNs) and Spatial Graph Neural Networks (GNNs). PINNs enforce biological conservation laws directly within the deep learning loss function, enabling accurate parameter inference (e.g., local transmission rates, tool contamination probability, latency period duration) even from incomplete farm survey logs. Spatial GNNs model inter-farm sucker market trading networks, predicting regional disease jump-dispersal pathways across Sidama, Wolaita, and Hadiya agro-ecological zones.

### Optimal Control Theory & Model Predictive Control (MPC)

To derive realistic, feasible recommendations for farmers, we apply Pontryagin’s Maximum Principle within an optimal control formulation. The objective is to minimize both the disease burden (number of infected plants and contaminated tools) and the economic/labor costs of intervention.

The dynamic control functions evaluated include:

- **Tool Sanitation Control (*u*<sub>1</sub>):** Optimal frequency and timing of chemical or flame disinfectant application on harvesting tools.
- **Targeted Rogueing Control (*u*<sub>2</sub>):** Scheduled uprooting rate of symptomatic and adjacent latently infected plants to suppress transmission.
- **Vector Management Control (*u*<sub>3</sub>):** Targeted biopesticide or trapping interventions during peak floral insect blooming periods.

Using Receding-Horizon Model Predictive Control (MPC), intervention schedules continuously adapt based on real-time field surveillance data, ensuring that control measures keep the basic reproduction threshold below unity (*R*<sub>0</sub> < 1) while remaining strictly within local farming labor capacities.

| Research Component | Modeling & Machine Learning Integration | Feasible Optimal Control Implementation |
| :--- | :--- | :--- |
| Mechanical Tool Transmission | Compartmental tracking of tool contamination fitted with Bayesian MCMC field survey data. | Time-varying tool sanitation control optimizing chemical disinfectant use vs. labor capacity. |
| Insect & Vector Dynamics | Vector density system integrated with PINN spatial spread predictions across elevation gradients. | Target vector control directing biopesticide applications during peak floral sap blooming periods. |
| Soil Inoculum & Rogueing Management | Soil bacterial decay dynamics combined with spatial Graph Neural Networks (GNNs). | Receding-Horizon NMPC rogueing schedule establishing containment zones while minimizing plant loss. |

*Table 1: Integrated Methodology Architecture for EBW Containment*

## Expected Outcomes and Impact

The execution of this project will deliver concrete, feasible phytosanitary outcomes tailored to Ethiopian smallholders:

1. **Validated Epidemiological Model for EBW:** A calibrated mathematical framework quantifying transmission thresholds across Sidama, Wolaita, and Hadiya agro-ecological zones.
2. **Optimal Interventions under Labor Constraints:** Data-driven schedules specifying exact tool sanitation frequencies and rogueing radiuses that suppress disease transmission within realistic farm labor limits.
3. **Extension Decision Support System (DSS):** A lightweight mobile decision app allowing agricultural extension agents to input field symptoms and receive real-time, optimal containment recommendations.
4. **Measurable Disease Reduction:** Targeted reduction of EBW transmission by > 50% in pilot demonstration zones, directly safeguarding regional *Kocho* and *Bulla* starch food reserves for smallholder households.

## References

1. Blomme, G., Dita, M., Jacobsen, K.S., Pérez Vicente, L., Molina, A., Ocimati, W., Poussier, S. and Prior, P., 2017. Bacterial diseases of bananas and enset: current state of knowledge and integrated approaches toward sustainable management. *Frontiers in plant science*, 8, p.1290.
2. Egziabher, Y.G., Kebede, F., Mengistu, D.K., Tadesse, H.K., Mahari, M. and Welday, Y., 2020. Indigenous knowledge and socio-economic significance of Enset (*Ensete ventricosum* (Welw.) Cheeseman) cultivation and food processing in Sidama, Southern Ethiopia. *Ethnobotany Research and Applications*, 19, pp.1-17.
3. Haile, B., 2020. Distribution and Management of Bacterial Wilt (*Xanthomonas Campestris* pv. *Musacearum*) of Enset (*Ensete Ventricosum*) in Ethiopia: a Review.
4. Gebre, S.L., Woldeyohannes, A., Getahun, K. and Regassa, A., 2021. Determinants of the spatial distribution of enset (*Ensete ventricosum* Welw. Cheesman) wilt disease: Evidence from Yem special district, Southern Ethiopia. *Cogent Food & Agriculture*, 7(1), p.1889789.
5. Meta, S.S., Vancampenhout, K. and Swennen, R., 2022. Environment and management influence early performance and *Xanthomonas* wilt in Enset (*Ensete ventricosum*) in Gamo Highlands, southern Ethiopia.
6. Wolde, M., Ayalew, A. and Chala, A., 2016. Assessment of bacterial wilt (*Xanthomonas campestris* pv. *musacearum*) of enset in Southern Ethiopia. *African Journal of Agricultural Research*, 11(19), pp.1724-1733.
7. Yirgou, D., & Bradbury, J. F. (1968). Bacterial wilt of enset (*Ensete ventricosum*) caused by *Xanthomonas musacearum*. *Phytopathology*, 58(1), 111–112.

---

[Back to main page](../)
