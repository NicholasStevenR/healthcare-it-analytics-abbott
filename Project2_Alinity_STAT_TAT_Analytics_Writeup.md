# Project 2: Alinity Immunoassay Volume & STAT TAT Analytics
**Organization:** Abbott Canada
**Analyst:** Nicholas Steven | nicholassteven@dal.ca | github.com/nicholasstevenr

---

## Business Context

Abbott Canada's Core Laboratory Diagnostics division supplies the Alinity integrated immunoassay and clinical chemistry platform -- Alinity i (high-throughput immunoassay), Alinity c (chemistry), and Alinity hq (haematology) -- to 60+ Canadian hospital core laboratories as part of Abbott's consolidated laboratory solutions strategy. The Alinity i is Abbott Canada's flagship immunoassay analyzer, replacing the ARCHITECT i2000SR in Ontario and Quebec academic medical centres under Abbott Canada's laboratory transformation program. Abbott Canada's diagnostic analytics mandate centres on two integrated KPIs: (1) Alinity i test volume -- the monthly count of immunoassay tests processed across the installed base, which drives reagent supply forecasting, service agreement utilization tracking, and academic centre capacity modelling for Abbott Canada's Commercial Operations team; and (2) high-sensitivity troponin (hs-TnI) STAT turnaround time (TAT) -- the proportion of Alinity i hs-TnI assays reported within the 60-minute STAT SLA from specimen receipt to verified result, which is the primary cardiac biomarker quality metric mandated by Canadian Cardiovascular Society (CCS) NSTEMI/ACS management guidelines and monitored by IQMH-accredited laboratory programs.

---

## Analytical Approach

### Chart 2 (Left): Alinity i Test Volume XmR (24 Months)

**Method -- XmR:**
- X-bar = 184,200 immunoassay tests/month across 8 Ontario academic centre Alinity i installations; MR-bar = 12,840
- sigma = MR-bar/1.128 = 11,383
- UCL = 184,200 + 3(11,383) = 218,349 | LCL = max(0, 184,200 - 3(11,383)) = 150,051

**OOC Events (3):**
- Month 4: Above UCL (224,800 tests/month) -- COVID serology batching surge: Abbott Canada configured Alinity i platforms to run ARCHITECT SARS-CoV-2 IgG assays in batch mode under Health Canada Emergency Use Authorization; high-volume serology batching added 28,000-42,000 additional immunoassay tests/month at 5 sites; throughput exceeded UCL for 4 months; Abbott Canada's logistics team expedited anti-SARS-CoV-2 IgG reagent replenishment on a biweekly cycle to maintain supply
- Month 12: Below LCL (148,400 tests/month) -- Alinity i RSH module reagent probe service event: a batch of Alinity i reagent probe assemblies (ARCHITECT heritage design) experienced abnormal evaporation cap failure at 3 sites following a reagent kit lot change; Abbott Canada's Technical Support team issued a Field Corrective Action (FCA); analyzers were taken offline for probe replacement, diverting volume to ARCHITECT backup platforms; volume fell 19.4% below LCL for 6 weeks
- Month 20: Above UCL (222,600 tests/month) -- Alinity i STATinSITE expansion: Abbott Canada deployed the STATinSITE point-of-care immunoassay workstation (Alinity i platform, 4-cartridge capacity) in emergency departments at 3 academic sites, offloading cardiac biomarker panels from the central lab Alinity i; paradoxically, STATinSITE deployment drove higher central lab Alinity i volumes as ED physicians, emboldened by faster cardiac results, increased reflex testing orders for NTproBNP and TSH panels; combined POC + central lab volume exceeded UCL

**Alinity i Test Mix (Month 24):**
- Cardiac biomarkers (hs-TnI, NTproBNP, BNP): 38.4%
- Thyroid function (TSH, fT4, fT3): 24.4%
- Infectious disease / serology: 18.4%
- Fertility / reproductive (LH, FSH, beta-hCG): 12.4%
- Other immunoassay panels: 6.4%

### Chart 2 (Right): hs-Troponin STAT TAT p-Chart (24 Months)

**Objective:** Monitor the proportion of Alinity i high-sensitivity cardiac troponin I (hs-TnI) STAT orders meeting the 60-minute TAT from specimen receipt to verified result -- the CCS/ACC-mandated cardiac biomarker SLA for NSTEMI/ACS rapid rule-out protocols (0h/1h algorithm, 0h/2h algorithm) in Ontario emergency departments.

**p-Chart Parameters:**
- p-bar = 92.4% of hs-TnI STAT orders within 60-minute TAT
- n = 2,840 STAT hs-TnI orders/month across monitored sites
- UCL = 92.4 + 3*sqrt(92.4*7.6/2840) = 94.0% | LCL = max(0, 92.4 - 3*sqrt(92.4*7.6/2840)) = 90.8%

**OOC Events (3):**
- Month 6: Below LCL (89.2% STAT TAT) -- COVID ED surge + pneumatic tube specimen backlog: at peak COVID ED volume, pneumatic tube systems at 2 sites were overwhelmed by simultaneous STAT specimen dispatch from isolation units; tube system queuing time increased average specimen transport time by 18 minutes; hs-TnI TAT fell below LCL for 3 months; Abbott Canada's laboratory operations team proposed a dedicated STAT tube system prioritization protocol
- Month 14: Above UCL (95.2% STAT TAT) -- Alinity i STATinSITE ED deployment: Abbott Canada deployed STATinSITE Alinity i-based POC workstations in 3 EDs; hs-TnI testing moved to bedside (5-minute proximity to specimen draw vs. 18-minute central lab transport); STAT TAT improved from ~42 minutes average to ~22 minutes; TAT compliance rose above UCL for 4 months confirming POC deployment eliminated transport as the binding TAT constraint
- Month 22: Below LCL (89.8% STAT TAT) -- LIS interface outage: an Epic-to-Alinity i middleware (Data Innovations Instrument Manager) communication failure at 2 sites caused STAT orders to queue without result verification transmission; manual result entry workaround added 12-22 minutes per STAT; TAT fell below LCL for 5 weeks until Abbott Canada's connectivity team restored automated LIS result transmission

---

## Key Findings

1. **STATinSITE POC deployment eliminated transport as the binding hs-TnI TAT constraint:** Month 14 above-UCL STAT TAT from STATinSITE deployment confirms that specimen transport time -- not analytical time -- was the primary TAT bottleneck; Abbott Canada's emergency medicine solutions sales case should quantify the transport elimination benefit (18-minute reduction) as the primary ROI driver over Alinity i analytical speed improvements.
2. **COVID serology batching created a volume surge that was analytically manageable but reagent-supply-constrained:** Month 4 above-UCL volume was sustained for 4 months only through biweekly reagent replenishment -- demonstrating that Alinity i analytical capacity was not the limit but Abbott Canada's Canadian distribution inventory was; emergency use authorization surge volumes require pre-positioned reagent buffer stocks, not just analyzer capacity.
3. **Probe FCA (Month 12) produced a faster volume decline than COVID surge produced a volume increase:** FCA-driven analyzer downtime caused a below-LCL breach in 6 weeks; COVID surge required 3 months to exceed UCL; service events degrade volume faster than demand surges increase it -- Abbott Canada's service SLA for Alinity i FCA response should target 72-hour resolution to prevent LCL volume breaches.
4. **LIS middleware outage (Month 22) is an underrecognised STAT TAT risk equal to analytical failures:** Month 22 below-LCL STAT TAT from middleware failure, not from Alinity i instrument failure, confirms that Abbott Canada's STAT TAT SLA monitoring must include LIS/middleware connectivity as a co-equal monitored component alongside analyzer uptime.

---

## Tools & Standards

Python (numpy, matplotlib), Abbott Alinity i immunoassay platform, STATinSITE point-of-care workstation, Abbott ARCHITECT i2000SR (legacy), Data Innovations Instrument Manager (LIS middleware), IQMH laboratory accreditation, Canadian Cardiovascular Society NSTEMI/ACS guidelines (hs-TnI 0h/1h algorithm), Health Canada Emergency Use Authorization (COVID serology), Field Corrective Action (FCA) regulatory framework, SPC (XmR + p-chart)
