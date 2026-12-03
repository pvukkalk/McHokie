### What changed from the spec, and why?
* Our biggest change to note was implementing automated customer arrivals, which allowed customers to enter the restaurant before placing an order, like in a real-world fast-food restaurant. We also implemented a maximum drive-through capacity and a seperate queue for cars waiting to enter. These changes made our application more of a realistic simulation.
### What does “separation of concerns” mean to you after this project?
* In Week 10, I understood separation of concerns as dividing responsibilities by class. Now, I understand that it also involves how classes communicate with each other, what information they communicate, and which classes have the authority to modify that information.
### Where did keeping the model and view apart pay off?
* Keeping the model and view apart allowed us to make our application feel more like an actual simulation. The model represents what is happening within the restaurant, while the view allows the staff member to observe those events.
### What did adding your D4 feature reveal about your design — and what would you draw differently if you started over?
* Adding automated customer arrivals revealed that our initial design merged a customer waiting to order and a customer waiting to receive their order. If I were to redraw our system diagram, I would explicitly illustrate the order status transitions and the direction of observer notifications between classes.
### Where did MVC feel like overhead, and how did you handle it?
* MVC felt like overhead when implementing operations that required multiple models to be updated. For example, completing an order required updating its status, removing the customer from their respective line, removing the order from the shared order queue, and updating the display. We accomplished this by using the Observer pattern and by having the controller coordinate operations while allowing the model classes to manage their own data.
### How did your approach to using GenAI shift across all three projects? (Draw on your GenAI notes from each deliverable.)
* By Project 3, my approach to using GenAI had become more focused on understanding design decisions and the reasoning behind them. My approach to using GenAI did not shift much because I used it as a tool to understand rather than to generate full scripts.
