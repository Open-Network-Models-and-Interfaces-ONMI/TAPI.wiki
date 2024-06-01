**Date**
- 12 March 2024

_Disclaimer:_
_ONF is disbanding and merging into Linux Foundation._
_Until is not fully clarified and agreed under which entity this project will land,_
_no final decisions will be taken by the TAPI team for the TAPI next versions._
_TAPI team will at most agree recommendations, with final agreement postponed._

**Attendees**
- Andrea Mazzini
- Esther Le Rouzic (TIP OOPT/MUST)
- Nigel Davis
- Roshan Joyce
- Leo Nederlof
- Gabriele Galimberti
- Dominique Verchere
- Anders Lindgren


**Tentative agenda:**

- General update
  + Update on Linux Foundation
  + 2.5.0 Review: review issues and patches
  + Proposal to close all issues older than 2023
- Photonic Model: continue the fix/update of the transceiver provisioning model
  + check transceiver profile parameters
- Continue the discussion on digital payload of photonic media
- Model for Multi-technology Network Interface


**Next Call, March 19**

- Update on Linux Foundation
- 2.5.0 Review: approve draft patches
- Photonic Model: continue the fix/update of the transceiver provisioning model
  + check transceiver profile parameters
- Continue the discussion on digital payload of photonic media
- Model for Multi-technology Network Interface
- Review 2.6.0 plan, agree priorities, assign owners

-------------------------------------------------------------------------------------
**Discussion item 1**

General update

40 mins

1) Move to LF
   + No updates regarding the TR-547/8 copyright
     - No indication if the name will remain TR or something different
   + Agreed to upload the TAPI 2.4.0 blog at Github (2.5.0 draft already present)
   + Nigel and Lyndon have provided the MoU draft to TIP for review
     - Lyndon has forwarded the copy reviewed by TIP to Scott Nicholas at Linux Foundation for final review and approval 
   + Andrea will contact Kam to start planning the publication of TAPI at ITU-T
     - Explore a possible MoU also with ITU-T and MEF

2) 2.5.0 Review: plan for corrections and enhancements
   + Andrea shows the used process for bugs/regressions, applicable to any TAPI delivery:
     1) an issue is opened with the description of the issue
	 2) a patch is drafted
	    - the patches are defined in separate Yang modules, as augments constructs
        - this allows to maintain unaltered the originally delivered Yang modules
   + Issues and patches:
     - https://github.com/OpenNetworkingFoundation/TAPI/issues/568
	   https://github.com/OpenNetworkingFoundation/TAPI/blob/tapi-2_5_0-fixes/TAPI-FIXES/YANG-Patches-Draft/tapi-patch1-photonic-media.yang
	 - https://github.com/OpenNetworkingFoundation/TAPI/issues/569
       https://github.com/OpenNetworkingFoundation/TAPI/blob/tapi-2_5_0-fixes/TAPI-FIXES/YANG-Patches-Draft/tapi-patch1-notification.yang
   + Nigel and Andrea resp. R&Ds approve the patches
   + Esther has presented the TAPI 2.5.0 patches to TIP MUST
     - Esther will inform TAPI team in case a dedicated meeting will be called

 
 3) Proposal to close all issues older than 2023
    + Andrea shows the almost 100 open issues, almost all being pretty old
	  - proposal is to close all issues older than 2023
	  - agreed, but for the issues opened by Service Providers - for further review
	  - the other issues will be closed adding a comment like:
	    + "This issue has been closed due to the lack of activity for more than one year.
		   Please reopen it if follow up is necessary."


-------------------------------------------------------------------------------------
**Discussion item 2**

[Transceiver Model](https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI/discussions/578)

70 mins

-------------------------------------------------------------------------------------