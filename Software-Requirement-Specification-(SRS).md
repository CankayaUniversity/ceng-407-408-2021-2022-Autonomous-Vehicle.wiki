> > 
***
# Software Requirement Specification (SRS)

<table align="center">
<td align="center">
<h3>
<b>
Ali BOZDOĞAN, Aleyna DEDE, Eylül ERDOĞAN 
<br>
Department of Computer Engineering, 
Cankaya University, Dec 4, 2021
</b>
</h3>
</td>
</table>

***

* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#-introduction-">Introduction</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#turkish-defence-industry-products">Purpose of This Document</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#turkish-defence-industry-products">Intended Audience and Reading Suggestions</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#turkish-defence-industry-products">Scope of the Project</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#turkish-defence-industry-products">Glossary (Definitions, Acronyms, and Abbreviations)</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#turkish-defence-industry-products">References</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#turkish-defence-industry-products">Overview of Document</a>
* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#-introduction-">Overall Description</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#turkish-defence-industry-products">Product Perspective</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#turkish-defence-industry-products">Product Functions</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#turkish-defence-industry-products">User Classes and Characteristics</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#foreign-defence-industry-products">Controller as a Soldier</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#foreign-defence-industry-products">Defender&Attacker Team</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#foreign-defence-industry-products">Technician</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#foreign-defence-industry-products">Commander</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#foreign-defence-industry-products">Enemy as Human & Object</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#foreign-defence-industry-products">UGV</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#turkish-defence-industry-products">Operating Environment</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#turkish-defence-industry-products">Constraints</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#turkish-defence-industry-products">Dependencies and Assumptions</a>
* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#-introduction-">Requirement Specification</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#turkish-defence-industry-products"> Interface Requirements</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#foreign-defence-industry-products">User Interfaces</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#foreign-defence-industry-products">Hardware Interfaces</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#foreign-defence-industry-products">Software Interfaces</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#foreign-defence-industry-products">Communication Interfaces</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#turkish-defence-industry-products"> Detailed Description of Functional Requirements</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#foreign-defence-industry-products">Use Case Diagram</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#foreign-defence-industry-products">Use Cases</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#turkish-defence-industry-products"> Non-Functional Requirements</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#foreign-defence-industry-products">Performance Requirements</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#foreign-defence-industry-products">Safety Requirements</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#foreign-defence-industry-products">Security Requirements</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#foreign-defence-industry-products">Software Quality Attributes</a>
* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Literature-Search#-introduction-">References</a>


