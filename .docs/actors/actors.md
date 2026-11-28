# Actors

_Owner: TODO · Last reviewed: TODO_

<!-- Draft rows. Confirm or replace them as the scope is agreed. -->

| Actor Name       | Actor Type     | Description                                                                                  |
| ---------------- | -------------- | -------------------------------------------------------------------------------------------- |
| Traveller        | Primary        | End user who searches for flights and stays, compares offers, books, pays and manages bookings. |
| Property Owner   | Secondary      | Lists a property, manages rooms, rates and availability, and accepts bookings.               |
| Airline / Supplier | External     | Provides flight inventory and fares, through an API or a seeded dataset.                     |
| Payment Gateway  | External       | Third-party service that processes charges and refunds.                                      |
| System           | Administrative | Automated, time-triggered behaviour, such as expiring unpaid bookings or sending reminders.  |
| System Admin     | Administrative | Platform operator who manages users and properties and handles escalations.                  |
