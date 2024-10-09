| | |
| ------------- | ------------- |
| <b>Spec reference:</b> JDA Id or versions  |Name [yourname] = ___|
| <b> Defect reference</b> JIRA id & Its state <br>Defect state to be Analysis & Predesign task state to be in review state  | |
| Is the reported issue valid as per spec ?  |  |
| <b> Impediments </b> raised |  |
| <b> DEPENDENCIES</b> - HLD, RTE, COM, DIAG, MEET, AUTOSAR, HMI, MW, ALERTS, DISPLAY, BSP, GIP INFRA |  |
| If dependency is there , then <b>created and provided task to respective TT ? </b> |  |
| <b> Defect : Root Cause Review </b><br> - Root cause to be confirmed with evidence and to be reviewed with Reviewer |  |
| <b> Defect : Counter Measure Review</b> -Counter measure reviewed and resolution details updated in JIRA |  |
| <b> Any additional changes </b> planned to fix  other than the mentions in CM in defect resolution details<br>- In addition to defect fix , any other defects are planned to fix in this defect<br>- If any other issue is also fixed as part of this defect fix, then is it linked in the JIRA as Implements ?|  |	                                                         
| <b>Affected Files</b> list & its affected Func/Block in each file  |  |
| <b>Design Decision</b> for either Manual code update & MATLAB design update |  |
| <b>Impact Analysis of Changes:</b><br>-affected components  to be identified and include In testing scope <br>-if affected component in in other FG, then  provide task for resp. APP component for IA & testing if required |  |
| Any <b>build changes</b> required to adapt this changes ? <br>cmake update or conditional compilation or stub changes |  | 
| <b>Static Analysis</b> required or not ? <br>-If required, then existing count to be taken from latest release KW report and<br>check for any functional impact warning or Critical/Error warning that can be fixed  - only for programs not in PT1 stage,<br>confirm it with STL |  |
| <b>FTP</b> availability : Reuse from other programs or need to update   |   |  
| <b>UTP</b> availability : can be reusable from other programs<br>but  need to capture the defect use case to cover the failed/missing  case |  |
| <b>UTP Existing Coverage if applicable:</b><br> either VCAST or MBD covera |  |
| <b>Testing Scope</b> - impacted components, abnormal scenarios, sleep wakeup, any long run testing, any automated <br>testing required, special HW tools |  |
| <b>Sweep Review required ?</b> <br>-If required, Create separate task under story and provide the task id reference |  |
| <b>IA of Defect</b> to be updated and revisit after FTR review |  |
| <b>Manifest Update required ?</b><br>Required for Bookshelf components, then IA of tag update to be done such as<br>-If any tag jump . JIRA item cloned in this program to take up the latest tag,<br>-HLD or build  update required to adapt the tag,<br>-Tag naming convention to be followed and decide tag name during MR review in case of new tag creation<br>-Master branch tag to be updated in manifest,<br>-any program specific DEP MR linked as DEP MR,<br>-Tag comment to be updated with proper & valid & meaningful comments as it cannot be modified later<br>and tag comment shall be useful for future ref|   |
| <b>Delivery Stream :</b><br>-If new stream, then variant specific changes to be taken care  if applicable |   |
| <b> Defect applicable to variants as per spec to be identified </b> <br> Variants such as P33A MY26 , P33B MY26, P42QR MY26, P42V MY27, P13A MY24, etc. | |
| <b> Defects to be cloned to all applicable variants</b><br>Send a mail to STL for cloning defects to other applicable programs| |