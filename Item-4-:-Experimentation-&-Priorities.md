A. **Experimentation**:

**Our main goal**: Within five years, our goal is to build a program and/or application that allows stylists, businesses, and clients to easily book and schedule appointments and manage data regarding their business in terms of product and client details. This program should also have an AI that knows to reach out and remind a client of their next appointment, and contact product manufacturers for lack of a product and/or tools in the salon. This app includes a GPS to the stylist (with client permission) so they know how close their clients are to the salon to prepare in a timely manner, or can take a coffee break in between clients and know when one of them is running late (using a similar API that Doordash and Uber used).

**Our creation and test strategy**: To begin, we ask about features that people want and implement them in out product. To test our product, we build a skeletal prototype utilizing simple HTML, CSS, Javascript. We could go the extra mile and use React to make the project more presentable. Through these options (CSS/Javascript/React), we can add resizability so users can view the screens from smaller devices such as tablets and cellular phones. This would provide us the user interface for the program and/or app to function. To test the storage of logic and data, we could utilize MongodB, mySql, and Firebase as possible options. The database will store clients’ information such as their number, email, and password; as well as resources such as the company and supplier contacts for when products run out. All of the logic to handle these types of information will need to be developed through programming languages such as Javascript as otherwise, the database will only store information while not knowing what to do with it. At some point, we could utilize the API, as software that Doordash and Uber use to track location and provide distance and time estimations for guest arrival on a map. This API will be tested through Postman in order to see if the API is linked and is working reliably. In addition to database technologies and APIs, each of the applications used to create programs, sites, and other applications is FREE. The only cost would most likely be to deploy the prototype, and I would choose to do that through Heroku for stability. These applications that we use for creating this prototype can debug and test whether data can be retrieved or loaded. As for the participants, we will create an incentive for them to test our product, either a free trial or a get a full version of the app for free at launch.

**Experiment 1**: To further test if the prototype works, we need to have a salon try our product to see if it works well with its business model. For our first experiment, we are testing to see if the GPS tracking is reliable and displays accurate information about the client's location.

**Experiment 2**: Test the prototypes ability to accurately create a highly functional connection from client -> Salon -> distributor, and allowing for transactions that are seem-less by seeing if distributors can be contacted by the salon for products, and if clients can book their appointments.

B. **Priorities**: 

We must test whether or not the prototype can:
* Load Properly (everything, the buttons, layout, icons, whether they work “on-click” or not)
* Can accurately store and retrieve correct information from customers, salon owners, and employees
* Can contact the consumer and/or manufacturer on a timely basis and even store their information upon signup
* Tracking API works properly
* Satisfies the needs of the customer

If the prototype has serious problems where the page doesn’t load and certain features aren’t working properly (such as contact information not being able to be saved and displaying incorrect information), this could tarnish the reputation of our prototype, causing companies and businesses to be less likely to invest in our product.


