In the evaluation phase we evaluate the results gained in the experimentation phase and check our hypotheses. Identified issues will be handled within the next iteration.

## Validation of Hypotheses
**1. Hypothese** <br> 
* _We believe that using a Foodle DeliveryBox with an NFC Tag saves time eating at home in comparison to a visit in a restaurant. We know we are right when time saving for users is on average 20%._

We split the subjects into two user test groups. We measure the time each user needs on the preset itinerary as outlined below: <br>
Restaurant way:<br>
Office → Restaurant → Order → Eat → Home → Finish <br>
Foodle way:<br>
Office → Home (in meantime start kitchen by App) → arrive home and put food into oven → wait for food to finish → Eat → Finish 

**Restaurant way:** <br>
The data collection for the way from the restaurant to the home was not done by actively measuring the time needed by the users, but by asking how long a restaurant visit takes on average from the user's perspective. <br>
Average time of control group 1 (Restaurant): 3 hours <br>

**Foodle way:** <br>
The data collection for the Foodle way was done by questioning how long it takes on average to get from work to home and how long the favourite food needs in the oven. It is assumed that the FoodleBox will be delivered at the agreed time. <br>
Average time of control group 2 (Foodle): 2 hours <br>

Difference between both groups: 33% <br>

**The first hypothese was right**.
<br>
<br>
**2. Hypothese** <br>
* _We believe that using Foodle DeliveryBox with an NFC Tag provides users the same experience like in a restaurant. We know we are right when 20 users test our solution and 13 users confirm this._<br>

12 out of 20 users declined having a restaurant experience. The restaurant feeling didn't came up even though the light and music settings helped creating an equivalent ambience. 
The main criticism from the user feedback was that too many manual steps of food preparation have to be done by the user. Compared to a normal restaurant visit, it was noted that the ingredients should not be put into the smart oven by the user himself, nor should it be necessary to set the table by himself.

**The second hypothese was wrong**. <br>

<br>
<br>

## Check of IoT Design principles 
Does our IoT application fulfil the IoT Design Principles?
* _Invisibility_

* _Manual Override_

* _Feedback_ <br>
User receives feedback as soon as an action has been successful, e.g. when the scan of the RFID tag has worked or the meal is prepared. 

The fundamental idea of IoT is to embed smart objects (devices with sensors and communication technologies) in our environment.
The device as such is still fully recognizable and usable but has additional benefits for the user due to the embedded computer:

Sensors record the environment of the object and the user interactions with the object.
Network capabilities enable the networking with other smart objects, the access to internet services or the interaction with people.
The smart object captures the user’s situation and reacts accordingly. In order to ensure that the technology reacts/interacts to a certain extent in the same way as a user would do, it is recommended that the design principles characteristics of IoT are observed during the development process.

We observed the following three design principles during the development of our IoT application:

Invisibility
The Invisibility of an IoT application is given if the technology works in the background, i.e. the user does not have to use the technology separately nor in addition to the object.
Manual Override
The principle of manual override means that a user intervention overwrites the automatic settings of the IoT application. A manual priority must be recognized and accepted by the system.
Feedback
This principle reflects the balance act between the invisible technology and traceability of behaviour. The invisibility must not go so far that system states are no longer comprehensible for the user.
The fitting of our solution was checked with regards to these design principles in the evaluation phase.

## Media Breaks
### Elimination of initial Media Breaks 
1. Making table booking by phone (Not when making reservation online) <br>
→ Irrelevant within the Foodle solution, as table reservation is no longer required.
2. Ordering food with a physical menu <br>
→ Both selection and ordering is done directly in the FoodleApp.
3. Taking orders with a physical notebook (Not when using a digital device) <br>
→ Order is made available to the supplier on the Foodle platform. 
4. Transferring order from system to kitchen (Not when using a digital device)
5. Matching prepared meal to table order
6. Preparing the table bill <br>
→ Prices for offered meals are stored directly in the FoodleApp by the supplier.
7. Paying the bill <br>
→ Payment is made directly when ordering via the preferred payment method in the FoodleApp.

### Media Breaks of FoodleApp after Iteration 1
1. Transmission of the order information to the supplier.
2. Transmission of the delivery information to the FoodleApp.
3. Scanning the NFC tag on the supplied FoodleBox to adopt the settings for the Smart Home & Kitchen devices.

With the FoodleApp Iteration 2 we are aiming to avoid the following Media Break: 3 <br>
Media Break 1 and 2 can not be eliminated at this time as they are dependent on a third party provider.

## Identified issues
Which issues have we identified and therefore need to be solved within the next iteration?
* Too many manual steps for user to order his meal?
* The restaurant feeling is not there yet?

Identified Media Breaks and Issues of the FoodleApp after Iteration 1 are considered in the Co-Creation Phase of Iteration 2.

## Collecting & discussing what we have experienced so far ... 
![](https://github.com/Einarmiger-Axolottll/Foodle-IoT-HHZ/blob/master/Medien/Couching.jpg)