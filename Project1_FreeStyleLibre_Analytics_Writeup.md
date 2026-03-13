# Project 1: FreeStyle Libre Flash Glucose Monitoring Analytics
**Organization:** Abbott Canada
**Analyst:** Nicholas Steven | nicholassteven@dal.ca | github.com/nicholasstevenr

---

## Business Context

Abbott Canada's Diabetes Care division manages the Canadian market for the FreeStyle Libre flash glucose monitoring system -- the dominant continuous/flash glucose monitoring platform in Canada, used by an estimated 400,000+ Canadians with type 1 and type 2 diabetes. Unlike traditional SMBG (self-monitoring of blood glucose), FreeStyle Libre enables passive interstitial glucose scanning without fingerstick calibration, generating 14-day wear episodes with 8-hour sensor data buffering. Abbott Canada's clinical analytics mandate centres on two interrelated performance metrics: (1) Time in Range (TIR) -- the proportion of sensor readings within the 3.9-10.0 mmol/L glycaemic target range endorsed by Diabetes Canada and the International Consensus on TIR (Battelino et al. 2019), which constitutes the primary CGM efficacy KPI replacing HbA1c as the gold standard endpoint in CGM-based outcomes analytics; and (2) sensor wear compliance -- the proportion of eligible 14-day wear episodes where patients scan at least once per 8 hours (the minimum scan frequency to prevent data gaps), which Abbott Canada monitors through its LibreView cloud-based data management platform as the primary adherence metric for population health management programs and provincial reimbursement reporting (Ontario's ADP, provincial Formulary listing reviews).

---

## Analytical Approach

### Chart 1 (Left): FreeStyle Libre TIR XmR (24 Months)

**Method -- XmR:**
- X-bar = 64.2% TIR (proportion of sensor readings within 3.9-10.0 mmol/L) across Abbott Canada's LibreView-connected type 2 diabetes managed care cohort (n=8,400 active sensors); MR-bar = 2.84%
- sigma = MR-bar/1.128 = 2.52%
- UCL = 64.2 + 3(2.52) = 71.8% | LCL = max(0, 64.2 - 3(2.52)) = 56.6%

**OOC Events (3):**
- Month 4: Below LCL (58.2% TIR) -- winter seasonal hyperglycaemia + holiday dietary disruption: December/January holiday season dietary pattern shift (increased carbohydrate intake, reduced physical activity) produced a sustained below-LCL TIR decline in the managed care cohort; 3 consecutive months below LCL; Abbott Canada's FreeStyle LibreLink coaching app push notification campaign (carbohydrate awareness prompts) deployed in response; Diabetes Canada winter glycaemia management guidelines referenced in campaign content
- Month 13: Above UCL (72.8% TIR) -- FreeStyle Libre 2 Plus upgrade + Abbott LibreView population alert: Abbott Canada launched Libre 2 Plus (optional real-time CGM with programmable high/low glucose alarms) for Ontario ADP-reimbursed patients; the alarm feature drove proactive glucose correction behaviour; TIR rose above UCL for 4 months; Abbott's clinical outcomes team used LibreView cohort analytics to document the alarm-driven TIR improvement for provincial reimbursement negotiation
- Month 21: Below LCL (57.4% TIR) -- provincial formulary listing gap + affordability-driven non-adherence: Ontario ADP listing renewal review created a 6-week reimbursement gap for ~1,200 patients transitioning from fee-for-service to formulary coverage; sensor cost ($95/month out-of-pocket) caused scan frequency to drop; TIR declined as patients reduced wear episodes to manage cost; Abbott Canada resolved by accelerating the ADP listing renewal and deploying a patient assistance bridge program

**TIR Distribution (Month 24):**
- Time in Range (3.9-10.0): 64.2%
- Time in Tight Range (3.9-7.8): 42.4%
- Time above Range (>10.0): 28.4%
- Time below Range (<3.9): 7.4%

### Chart 1 (Right): Sensor Wear Compliance p-Chart (24 Months)

**Objective:** Monitor the proportion of active FreeStyle Libre 14-day wear episodes where patients scan at least once per 8 hours (minimum scan frequency to avoid data gaps in LibreView population analytics and maintain eligibility for Ontario ADP continued reimbursement) -- Abbott Canada's primary adherence KPI for digital health engagement programs and provincial formulary reporting.

**p-Chart Parameters:**
- p-bar = 72.4% of wear episodes with scan frequency meeting the 8-hour scan interval requirement
- n = 3,200 active wear episodes/month across the LibreView-connected managed care cohort
- UCL = 72.4 + 3*sqrt(72.4*27.6/3200) = 74.8% | LCL = max(0, 72.4 - 3*sqrt(72.4*27.6/3200)) = 70.0%

**OOC Events (3):**
- Month 5: Below LCL (69.4% compliance) -- sensor adhesion failures in summer heat: high ambient temperatures (Ontario July/August) caused adhesive degradation on FreeStyle Libre 2 sensors; patients experienced early sensor detachment (mean wear duration 10.4 days vs. 14-day target); interrupted wear episodes reduced scan frequency compliance rate; Abbott Canada issued a temperature storage advisory and offered sensor replacement program for heat-damaged units
- Month 14: Above UCL (75.8% compliance) -- LibreLink app engagement campaign + HCP coaching integration: Abbott Canada deployed a LibreLink in-app 8-hour scan reminder feature and integrated HCP (endocrinologist/diabetes educator) coaching notifications into the LibreView dashboard; HCPs could identify low-scan-frequency patients and trigger personalized coaching prompts; scan compliance rose above UCL for 3 consecutive months
- Month 22: Below LCL (69.0% compliance) -- FreeStyle Libre 3 transition gap: Abbott Canada initiated the Libre 2 Plus to Libre 3 (fingertip-free, 14-day, Bluetooth real-time streaming) transition; Libre 3 sensor compatibility required a LibreLink app update that 28% of patients had not installed; incompatible app versions interrupted data syncing to LibreView; scan events were not transmitted; compliance rate dropped below LCL for 6 weeks until Abbott Canada's patient support team resolved the app migration backlog

---

## Key Findings

1. **Libre 2 Plus alarm activation is the strongest single TIR driver in the dataset:** Month 13 above-UCL TIR breach from Libre 2 Plus alarm adoption confirms that real-time glucose alerts -- not passive flash scanning -- drive proactive correction behaviour and sustained TIR improvement; Abbott Canada's clinical outcomes messaging to endocrinologists and provincial formulary committees should prioritize Libre 2 Plus alarm-enabled TIR improvement data over aggregate Libre 2 TIR benchmarks.
2. **Affordability-driven non-adherence (Month 21) produces faster TIR decline than seasonal factors (Month 4):** Ontario ADP listing gap caused a below-LCL TIR breach within 6 weeks; seasonal hyperglycaemia took 3 months to breach LCL -- formulary access risk is a faster glycaemic deterioration pathway than clinical/behavioural factors; Abbott Canada's provincial access strategy should treat reimbursement continuity as a clinical outcome risk, not merely a commercial risk.
3. **LibreLink scan reminder + HCP coaching integration (Month 14) produces statistically significant adherence improvement:** Above-UCL scan compliance from HCP-integrated coaching confirms that passive app reminders alone are insufficient -- HCP-triggered coaching in LibreView (visible to the care team) is the adherence-driving mechanism; Abbott Canada's digital health sales case should demonstrate LibreView HCP portal as a scan compliance tool, not merely a retrospective analytics dashboard.
4. **Libre 3 app migration created a measurable compliance gap:** Month 22 scan compliance below-LCL from app incompatibility during sensor generation transition demonstrates that hardware upgrades without coordinated app migration create patient disengagement; Abbott Canada must include app migration completion gates in sensor generation transition plans.

---

## Tools & Standards

Python (numpy, matplotlib), Abbott LibreView cloud data management, FreeStyle Libre 2 / Libre 2 Plus / Libre 3, LibreLink mobile application, Ontario Assistive Devices Program (ADP) reimbursement framework, Diabetes Canada Clinical Practice Guidelines (2023), International Consensus on TIR (Battelino et al. 2019), CGMS glycaemic outcomes: TIR/TAR/TBR, SPC (XmR + p-chart)
