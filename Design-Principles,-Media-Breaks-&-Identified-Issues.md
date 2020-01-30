## Check of IoT Design principles 
Does our IoT application fulfil the IoT Design Principles?
* _Invisibility_ <br>
The user does not see the technology, Foodle connects the different IoT devices in the background via IFTTT. Hence, the user does not have to control the smart devices, such as the lamp, separately.
* _Manual Override_ <br>
When ordering, the user can adjust the original ingredients list for the chosen meal directly by adding or removing items. Furthermore, the user can always adjust the cooking time of the oven if he wishes to have the meal cooked differently, e.g. more crisp or done. 
* _Feedback_ <br>
The user receives feedback as soon as an action has been successful, e.g. when the scan of the NFC tag worked or the meal is ready to be eaten. 

The fundamental idea of IoT is to embed smart objects (devices with sensors and communication technologies) in our environment.
The device as such is still fully recognizable and usable but has additional benefits for the user due to the embedded computer:

Sensors record the environment of the object and the user interactions with the object.
Network capabilities enable the networking with other smart objects, the access to internet services or the interaction with people.
The smart object captures the user’s situation and reacts accordingly. In order to ensure that the technology reacts/interacts to a certain extent in the same way as a user would do, it is recommended that the design principles characteristics of IoT are observed during the development process.

We observed the following three IoT design principles during the development of our IoT application:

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

### Media Breaks of Foodle after Iteration 1
During the course of Iteration 1 we are identified the following new Media Breaks of Foodle:
1. Transmission of the order information to the supplier.
2. Transmission of the delivery information to the FoodleApp.
3. Scanning the NFC tag on the supplied FoodleBox to adopt the settings for the Smart Home & Kitchen devices.

## Identified issues
Performing the tests and the whole process in one go, some issues where identified:
1. In order to write the needed information on a NFC-tag, the supplier needs a specific device. In addition, they have to be cautious to put the tag on every box with the right tag. Once the tag is missing, it is not possible to activate the system. 
2. User has still a lot of manuell steps until he can enjoy his meal. The current process does not differ much from a simple (pizza) order. On the contrary the user has to scan a tag, before he can even start the meal preparation and the creation of the atmosphere. This step is usually not present in a restaurant
3. Depending on the meal, the cooking and possible preparation time can take up to 40 min to one hour. In a restaurant you also have waiting time but it seldom goes up to one hour. 

Identified Media Breaks and Issues of Foodle after Iteration 1 are considered in the Co-Creation Phase of Iteration 2.
