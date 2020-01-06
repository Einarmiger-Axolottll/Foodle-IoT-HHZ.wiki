## What are embedded Systems and Smart Objects ?

Embedded systems contain the combination of software and hardware components necessary to complete a specific functionality of task. These systems can have, but do not require, a user interface, with which the user can access the provided functionality. 

> An embedded system is an engineering artifact involving computation that is subject to physical constraints [1]

When integrating embedded systems in everyday objects like kitchen appliances, doorbells or clothing, a smart object is created. Smart Objects attempt to enhance the functionality of an object, while trying to hide the existence of the embedded system from the user. This is necessary to prevent the user from experiencing a media break, and thus decreasing the usability of the object. 

There are several embedded systems and smart objects involved in enabling this use-case. The central component is the kitchen appliance, which includes a computer that not only controls the processing of food, but also creates an interface to receive instructions from a smartphone or computer. The user's smartphone is also a typical use-case for an embedded system. However the user-interface plays a more central role for this device. The light bulbs as well as the smart speaker with Alexa are smart objects where a lot of the functionality is hidden to the user in order to provide a single interface such as lighting or voice assistance respectively. 

## Identification

In order for the system to receive information from external sources (e.g. products) an identification of such needs to be possible. In this case the identification of the food container as well as its contents must enable the system to execute the correct cooking program and light settings. Depending on the application scenario there are various identification solutions available. RFID Tags are typically used in warehouses or industry to track logistics throughout the production process. As these tags are re-writable, they provide the optimal medium for batch production or skid-based-systems. NFC technology builds upon RFID-frequencies in order to provide a more secure nearfield communication. This is especially relevant in access control or contactless payment solutions [2]. However in this case both of these technologies would offer much more functionality than needed in order to identify which product is contained in the food container. Therefore a simple QR-Code will suffice. A QR-Code can store a total of up to 4296 characters and is therefore more than capable of satisfying the requirements of this use-case [3].




### References

`[1] Henzinger T.A., Sifakis J. (2006) The Embedded Systems Design Challenge. In: Misra J., Nipkow T., Sekerinski E. (eds) FM 2006: Formal Methods. FM 2006. Lecture Notes in Computer Science, vol 4085. Springer, Berlin, Heidelberg`

`[2] https://www.ecom-ex.com/blog/post/rfid-vs-nfc-what-is-the-difference/`

`[3] https://www.qr-code-generator.com/qr-code-marketing/qr-codes-basics/`