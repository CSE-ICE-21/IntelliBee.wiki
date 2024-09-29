# Challenges
## Problems in Beekeeping 

![Diseases and Parasites](https://github.com/yasanthaniroshan/IntelliBee/blob/docs/Assets/Diseases.png)

_Source - [Diseases and Parasites](https://github.com/yasanthaniroshan/IntelliBee/blob/main/Assets/img110.jpg)_

Beekeepers face numerous challenges that threaten colony health and honey production. IntelliBee can address these issues through its intelligent monitoring system

### Problem - Disease and Pest Detection

![Small hive beetle](https://github.com/CSE-ICE-21/IntelliBee/blob/docs/Assets/img116.jpg)

* **Challenge** - Early detection of diseases such as American Foulbrood, European Foulbrood, Nosema, and pests like Varroa mites and Small Hive Beetles is essential to prevent colony collapse. These diseases and pests can spread quickly within a colony, compromising bee health and productivity.
* **Impact** - Disease outbreaks can decimate entire colonies, severely reducing honey production and causing financial loss for beekeepers. Varroa mites, for example, weaken bees by feeding on their bodily fluids and can transmit deadly viruses.

### Problem - Queen Health and Productivity

![Queen](https://github.com/CSE-ICE-21/IntelliBee/blob/docs/Assets/Bee_Queen.jpeg)

_Source - [Bee Spotlight: Honey Bee Queen](https://www.beeandbloom.com/blog/bee-spotlight-honey-bee-queen)_

* **Challenge** - A healthy queen is essential for colony growth, as she is responsible for laying eggs and maintaining the hive’s population. Queen failure, such as reduced egg-laying capacity or sudden death, can go unnoticed, leading to a sharp decline in hive strength.
* **Impact** - An undetected queen failure can lead to the colony becoming “queenless,” triggering worker bees to lay unfertilized eggs and resulting in the colony’s eventual collapse.

### Problem - Colony Strength and Swarming

![Land on gate](https://github.com/CSE-ICE-21/IntelliBee/blob/docs/Assets/swarming_land_on_gate.jpeg)

_Source - [Honeybee Swarms](https://www.bbka.org.uk/honeybee-swarms)_

* **Challenge** - Swarming is a natural reproductive process where a portion of the colony, along with the queen, leaves the hive to form a new one. While natural, it reduces the honey yield from the original colony, resulting in economic loss.

* **Impact** - If unmanaged, swarming can significantly reduce colony strength and honey production. The remaining colony may also struggle to recover if resources or bees are insufficient.

### Problem - Pesticide Exposure

![Pesticide Exposure](https://github.com/CSE-ICE-21/IntelliBee/blob/docs/Assets/Pesticides_exposure.webp)

_Honey bee colonies placed next to a citrus grove to produce a citrus honey crop. Bee exposure to pesticides can occur when they drink water, such as that in the irrigation pond shown in this figure, or when foraging on the crop._

_Source - [Minimizing Honey Bee Exposure to Pesticides](https://edis.ifas.ufl.edu/publication/IN1027)_


* **Challenge** - Exposure to pesticides from surrounding agriculture can harm bees, causing disorientation, paralysis, or death, and contaminating honey. Identifying and mitigating exposure to harmful chemicals is crucial for colony survival and product safety.
* **Impact** - Pesticide exposure can lead to immediate bee deaths and long-term health impacts on the colony. It also poses risks for honey contamination, making it unsafe for consumption and reducing its marketability.

### Problem - Environmental Factors

* **Challenge** - Temperature, humidity, and nectar flow greatly affect hive activity, bee health, and honey production. Beekeepers need to monitor these factors closely to ensure that conditions are optimal for colony growth and productivity.

* **Impact** - Extreme temperatures or improper humidity levels can cause stress on the bees, leading to decreased honey production, increased disease susceptibility, or hive abandonment.


## Problem Identification

### Colony Strength and Swarming

![Swarm in progress](https://github.com/CSE-ICE-21/IntelliBee/blob/docs/Assets/Swarm_in_progress.jpg)

_Source - [Absconding](https://theapiarist.org/absconding/#:~:text=Swarming%20is%20a%20risky%20business,usually%20leave%20behind%20almost%20nothing.)_

Swarming and absconding are two of the most serious challenges faced by beekeepers, directly affecting the sustainability and productivity of bee colonies. These natural processes, while inherent to bee behavior, pose significant risks to both colony health and beekeeper profitability. By identifying and addressing swarming and absconding as the primary problems, beekeepers can reduce economic losses and ensure better colony management.

#### Why Swarming and Absconding are the Main Problems
##### High Risk of Colony Loss

![United States Honey Bee Colony Losses](https://github.com/CSE-ICE-21/IntelliBee/blob/docs/Assets/US_Honey_Bee_Losses_2022_23_Abstract.jpg)

_Source - [United States Honey Bee Colony Losses](https://beeinformed.org/2023/06/22/united-states-honey-bee-colony-losses-2022-23-preliminary-results-from-the-bee-informed-partnership/)_

Swarming is a reproductive process where the queen and a large portion of worker bees leave the original hive to establish a new colony. However, this process comes with a high risk—only about 20% of natural swarms survive. The remaining colony is left with fewer bees, leading to reduced efficiency in gathering nectar and maintaining the hive.

Absconding, on the other hand, is even more catastrophic. During absconding, the entire colony (including the queen and all flying bees) abandons the hive, often leaving behind no resources or population. This leads to a complete collapse of the hive’s productivity and potential revenue for the beekeeper.

##### Economic Impact on Honey Production

![Consumption vs Price](https://github.com/CSE-ICE-21/IntelliBee/blob/docs/Assets/Honey_Consumption_vs_Price.png)

_Source [Consumption vs Price](https://www.decision-innovation.com/news/a-glimpse-of-iowas-honeybee-industry/)_

Both swarming and absconding reduce the number of worker bees available to collect nectar, care for brood, and maintain hive hygiene. As a result, honey production is severely impacted. The uncollected honey following swarming or absconding represents a direct financial loss for beekeepers, as fewer bees means less honey harvested over time.

Swarming typically halves the population of a hive, which directly translates to reduced honey output. Absconding results in an even larger loss, as there is no remaining workforce to continue honey production or maintain the hive.



### Calculation of Potential Losses from Honey Bee Colony Swarming

A calculation of the potential losses caused by honey bee colony swarming should consist of two parts 

- The value of Bees 
- The uncollected honey

**Calculation for honey bee colony swarming**

$\text{Potential losses } (L_{pot}) = P_{queen} + (P_{bee} * \text{NumOfBees}) + (L_{honey} * P_{honey})$

Where:
- $P_{queen} = Price\ of\ the\ bee\ queen\ (EUR)$
- $P_{bee}  = Price\ of\ one\ bee\ (EUR)$
- $\text{NumOfBees} = Number\ of\ bees\ leaving\ the\ hive\  (\text{all worker bees in the colony} * 0.75)$
  - Small colony: up to 7000 worker bees
  - Large colony: up to 30,000 worker bees
- $L_{honey}  = Potentially\ uncollected\ honey\ (kg)\ (\text{half of the average honey production per colony per season})$
- $P_{honey} = Honey\ price\ per\ kg\ (EUR)$

_Source - [Evaluation of the Economic Importance of Remote Honey Bee (Apis mellifera) Colony Swarming Detection](https://www.mdpi.com/2077-0472/11/10/967)_



## Problem Validation

![Agriculture Department Labuduwa](https://github.com/CSE-ICE-21/IntelliBee/blob/docs/Assets/Assets/Agriculture_Department_Labuduwa.jpeg)

Through discussions with beekeeping experts and stakeholders at the Sri Lanka School of Agriculture (Labuduwa) several key problems in the beekeeping industry were identified and validated. The primary issues include swarming, absconding, disease management, and environmental monitoring, with swarming emerging as the most critical challenge in need of immediate intervention.


### Why Swarming is the Primary Issue

Among these validated problems, swarming stood out as the most critical challenge for beekeepers in Sri Lanka. The reasoning for focusing on swarming includes 

**High Frequency** - Swarming occurs more frequently than absconding, making it a regular concern for beekeepers.

**Economic Impact** - The financial losses associated with swarming are significant due to the reduction in bee populations and honey production. Preventing swarming can directly improve a beekeeper's profitability.

**Difficult to Detect** - Unlike diseases or pests, which may show visible signs, swarming can happen without clear early indicators. This makes it harder for beekeepers to intervene without the aid of advanced monitoring systems.


### Resource Persons

**Duminda Munidasa** \
_Bee Keeper_ \
94 71 036 3868

**Ravin  Kodithuwakku** \
_Agriculture Instructor_ \
94 71 818 2461

**Maya Wickramasinghe** \
_Department of Agriculture_ \
_Deputy Director_ \
94 70 466 74331

![Request Letter](https://github.com/CSE-ICE-21/IntelliBee/blob/docs/Assets/Assets/Assets/Request_letter.png)