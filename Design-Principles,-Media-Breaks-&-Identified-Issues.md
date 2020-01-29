## Check of IoT Design principles 
Does our IoT application fulfil the IoT Design Principles?
* _Invisibility_

* _Manual Override_

* _Feedback_ <br>
User receives feedback as soon as an action has been successful, e.g. when the scan of the NFC tag has worked or the meal is prepared. 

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

### Media Breaks of Foodle after Iteration 1
During the course of Iteration 1 we are identified the following new Media Breaks of Foodle:
1. Transmission of the order information to the supplier.
2. Transmission of the delivery information to the FoodleApp.
3. Scanning the NFC tag on the supplied FoodleBox to adopt the settings for the Smart Home & Kitchen devices.

## Identified issues
Which issues have we identified and therefore need to be solved within the next iteration?
* Too many manual steps for user to order his meal?
* The restaurant feeling is not there yet?

Identified Media Breaks and Issues of Foodle after Iteration 1 are considered in the Co-Creation Phase of Iteration 2.
