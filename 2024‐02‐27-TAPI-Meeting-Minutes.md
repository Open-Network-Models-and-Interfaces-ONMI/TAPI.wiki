**Date**
- 27 Feb 2024

Disclaimer:
ONF is disbanding and merging into Linux Foundation.
Until is not fully clarified and agreed under which entity this project will land,
no final decisions will be taken by the TAPI team for the TAPI next versions.
TAPI team will at most agree recommendations, with final agreement postponed.

**Attendees**
- Andrea Mazzini
- Esther Le Rouzic (TIP OOPT/MUST)
- Nigel Davis
- Brian Johnson
- Jonathan Sadler
- Anders Lindgren
- Leo Nederlof
- Gabriele Galimberti
- Kam Lam
- Roshan Joyce
- Ronald Zabaleta


**Tentative agenda:**

- General update
  + Update on Linux Foundation
  + Update on multi-SDO harmonization of Photonic Metrics
- Review contribution
  + https://github.com/OpenNetworkingFoundation/TAPI/blob/tapi-team-activities/TAPI-TEAM-ACTIVITIES/Contributions/TAPI_2.5.0_Review_26_02_2024.pptx
- Photonic Model: continue the fix/update of the transceiver provisioning model
- Continue the discussion on digital payload of photonic media
- Model for Multi-technology Network Interface
- Review 2.6.0 plan, agree priorities, assign owners


**Next Call, March 5**

- Update on Linux Foundation
- 2.5.0 Review: plan for corrections and enhancements
- Photonic Model: continue the fix/update of the transceiver provisioning model
- Continue the discussion on digital payload of photonic media
- Model for Multi-technology Network Interface

-------------------------------------------------------------------------------------
**Discussion item 1**

General update

30 mins

1) Move to LF
   + LF has recently confirmed that they will provide, without costs
     - Conference call platform and Github repository
   + Nigel recalls that the challenge is still the TR-547/8 copyright
     - TRs are used by TIP MUST to allow max interoperability
     - TRs are currently stored in an Apache 2.0 repository, but without any Apache statement in the documents
   + Nigel and Lyndon are preparing a draft for the MoU with TIP regarding the TRs
     - to formalize the TIP strong influence on TAPI TRs
     - defending and protecting from the overly liberal environment of LF
   + Andrea will contact Kam to start planning the publication of TAPI at ITU-T

2) Update on multi-SDO harmonization of Photonic Metrics
   + Nigel outlines the harmonization activity taking place in IETF
     - This activity originates from IETF work on pluggable (use cases and parameters)
     - See https://github.com/italobusi/actn-wdm-pluggable-modelling
   + Nigel will keep TAPI team updated


-------------------------------------------------------------------------------------
**Discussion item 2**

[Bugs, Patches](https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/discussions/579)
 
45 mins

-------------------------------------------------------------------------------------
Discussion item 3

Photonic Model: fix/update of the transceiver provisioning model

45 mins

Andrea shows the updated UML diagrams
- Andrea asks for a clarification regarding the comment of in-band-osnr "measured at reference point Ss"
  + Esther and Gabriele indicate that
    - "measured at reference point Ss" is to be intended as
    - "measured at transmission point", reference being G.698.2
    - It is the quality of the transceiver regarding the inserted noise, in trasmission
- Andrea asks for clarification regarding OSNR and Penalty unit of measurements
  + Esther confirms that, as defined by the IETF draft
    - the OSNR is "measured over 0.1 nm resolution bandwidth"
    - the Penalty is measured in pure dB, as it is a ratio applied to the OSNR
- Ronald suggests to consider the provisioning of the frequency offset, or drift
  + indicated the reference: IA OIF-C-CMIS-01.1 Table 7
  + for further discussion


-------------------------------------------------------------------------------------