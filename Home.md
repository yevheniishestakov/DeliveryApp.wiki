DeliveryApp is an application which helps determine the optimal path from current device location towards the destination through given waypoints, which is handyfor couriers. According to the requirements user(courier) must be able to scan QR code which will contain a name of the package and the coordinates of the place it should be delivered to. That information is encoded into QR code in the following format:

<Package name>;<Coordinates>. Example: Package 1;53.114979, 18.015579

Information about the packages is stored in the internal SQLite DB and presented to the user in the List view. When user hits "Show map" toolbar button the app selects the most remote point from the coordinates list and chooses it as a destination. Other coordinates from the same list are used as waypoints. App uses Google DirectionAPI to determine the best route.

The app uses Retrofit library in order to communicate with Google Direction API and parse the response. After response is received and parsed app displays it on the map. 

Improvements which will be introduced in the future:

* Introducing MVP design pattern to improve code maintainability.
* Replacing QRDroid with Google Mobile Vision library which also has a QR code scanning capability.
* Introducing Data binding
* Further UI improvements