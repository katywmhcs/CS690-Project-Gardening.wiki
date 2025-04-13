# Scenario: A Day in the Life of Lily

Morning

> Lily steps into her garden with a cup of tea, admiring the blooming roses and sprouting vegetables. She notices some yellowing leaves on her tomato plants and wonders, “Did I water them too much, or is it something else?”
 
Late Morning

> While flipping through her gardening books, Lily recalls planting tulip bulbs last month but can’t remember exactly where. “I should’ve written it down,” she mutters as she digs around, trying not to disturb the soil unnecessarily.
 
Lunch

> During lunch, Lily chats with her neighbor, who shares tips about pest control and fertilizing schedules. “You should note when you feed your plants,” they say. Lily nods, thinking it’s a great idea but has no system for tracking care routines.
 
Afternoon

> After lunch, Lily heads to the local garden center to buy seeds and supplies. She tries to remember which seeds she already has at home and ends up buying duplicates. “I really need a way to organize my inventory,” she sighs.
 
Evening

> At the end of the day, Lily reflects on how much joy her garden brings her but feels overwhelmed by all the little details she needs to keep track of. “If I could log planting dates, care routines, and my inventory, I’d feel so much more organized,” she resolves.


# Business Requirement
We create a software as a Garden Management Assistant.

Content:

* The application helps gardeners to log planting dates, care routines and inventory.

* Provides features for tracking plant health, recording gardening tasks, and managing seed inventory.

* Aims to minimize gardening errors like overwatering, duplicate purchases, and forgotten tasks.


# Use Cases
UC1. Track Plant Health:

* Lily wants to monitor the health of her plants, such as tracking issues like yellowing leaves or wilting stems. She needs a way to log the observed conditions and the maintenance tasks performed, including watering, fertilizing, and pest treatments.

> * Functional Requirement ([FR-1](https://github.com/katywmhcs/CS690-Project-Gardening/issues/1)): The system shall allow users to record plant health observations and maintenance activities. Users should be able to add descriptions, dates, and any actions taken (e.g., watering, fertilizing) to create a log entry for each plant. The log should be accessible for review and updates.

> * Non-Functional Requirement ([NF-1](https://github.com/katywmhcs/CS690-Project-Gardening/issues/2)): The interface for tracking plant health must be intuitive, visually clear, and easily navigable, particularly on mobile devices. Input fields should be clearly labeled, and adding new entries should require minimal effort.


UC2. Log Planting Dates:

* Lily needs to record when and where she planted bulbs to track the progress and ensure proper care routines. The system should support setting reminders for watering, fertilizing, and seasonal tasks.

> * Functional Requirement ([FR-2](https://github.com/katywmhcs/CS690-Project-Gardening/issues/3)): The system shall enable users to record the date and location of planting for each type of bulb or seed. Users should be able to set recurring reminders for essential care activities, and the system should send notifications at specified intervals.

> * Non-Functional Requirement ([NF-2](https://github.com/katywmhcs/CS690-Project-Gardening/issues/4)): The data entry process should be efficient, allowing users to log planting dates with minimal steps. The system should quickly retrieve stored information and display it clearly when needed.

UC3. Organize Inventory:

* Lily needs a way to manage her gardening supplies, including seeds, fertilizers, and gardening tools. The system should keep track of the quantity, purchase date, and expiration.

> * Functional Requirement ([FR-3](https://github.com/katywmhcs/CS690-Project-Gardening/issues/5)): The system shall maintain an inventory database that allows users to log items, including their names, quantities, purchase dates, and relevant notes (like best-before dates). Users should be able to update the inventory as items are used or replenished.
> * Non-Functional Requirement ([NF-3](https://github.com/katywmhcs/CS690-Project-Gardening/issues/6)): The inventory management interface should support quick searches and sorting by item name, date, or category. Filters should help users find specific items efficiently.


UC4. Schedule Gardening Tasks:

* Lily wants to stay on top of regular gardening tasks such as watering, fertilizing, pest control, and seasonal care. The system should allow her to set one-time or recurring reminders for each task.

> * Functional Requirement ([FR-4](https://github.com/katywmhcs/CS690-Project-Gardening/issues/7)): The system shall provide a scheduling module where users can create, edit, and delete reminders for various gardening tasks. Notifications should be sent as per the user-defined schedule, and completed tasks should be marked automatically or manually.

> * Non-Functional Requirement ([NF-4](https://github.com/katywmhcs/CS690-Project-Gardening/issues/8)): The reminder system must support customizable intervals (daily, weekly, monthly) and allow users to pause or cancel reminders without deleting them. The notification settings should be flexible and non-intrusive.


[Activity Diagram](https://github.com/katywmhcs/CS690-Project-Gardening/wiki/Activity-Diagram) - Activity diagrams model user workflows and system behavior for each major feature.

[Architecture](https://github.com/katywmhcs/CS690-Project-Gardening/wiki/Architecture) - The system follows a Layered Architecture.

[Domain Model](https://github.com/katywmhcs/CS690-Project-Gardening/wiki/Domain-Model) - Core classes and their relationships.

[UI Design](https://github.com/katywmhcs/CS690-Project-Gardening/wiki/UI-Design) - Console-based UI with a main menu.

[Deployment Document](https://github.com/katywmhcs/CS690-Project-Gardening/wiki/Deployment-Document) - Guide to download the app to your computer.

[User Documentation](https://github.com/katywmhcs/CS690-Project-Gardening/wiki/User-Documentation) - Steps by Steps guide to run the App.

## Prototype


## Constraints
* Must use .NET 8
* Must be a console application



