# System Architecture & Design

This section provides a detailed technical overview of the Ticket Reservation Application’s structure, data model, and behavioral logic.

## 1. Cloud-Based Architecture

The application utilizes a cloud-native architecture to ensure high availability and scalability. The system is composed of an Android frontend developed in Java and a backend powered by Firebase Firestore.

### High-Level Architecture Diagram
The following diagram illustrates the interaction between the user, the mobile application logic, and the cloud database.

![Untitled_Diagram drawio png](https://github.com/user-attachments/assets/545eab9a-941f-4717-806c-186866bd2255)


* **User Interaction**: The end-user interacts with the UI layer on an Android device.
* **Android App Logic**: This layer handles user input, processes business logic, and manages state.
* **Firebase SDK**: Acts as the bridge between the local application logic and the cloud services.
* **Firebase Firestore**: Provides a NoSQL cloud-based database for real-time data persistence and high availability.

## 2. Database Design (Firebase Firestore)

The system uses a document-collection model to organize data efficiently, supporting concurrent access and complex queries.

### Users Collection
* **Path**: `/users/{userId}`
* **Fields**:
    * `fullname`: String
    * `username`: String (Unique)
    * `password`: String
    * `email`: String (Unique)
    * `phone`: String (Unique)
    * `role`: String (customer | admin)

### Events Collection
* **Path**: `/events/{eventId}`
* **Fields**:
    * `name`: String
    * `category`: String (e.g., Movie, Concert, Sports)
    * `location`: String
    * `time`: Timestamp
    * `adminId`: Reference (Points to the creating admin)
    * `attendeeCount`: Number (Current number of reserved spots)

### Reservations Collection
* **Path**: `/reservations/{reservationId}`
* **Fields**:
    * `userId`: Reference (Points to the user who reserved)
    * `eventId`: Reference (Points to the reserved event)
    * `timestamp`: Timestamp

## 3. UML Diagrams

To meet the project criteria for comprehensive documentation, the following diagrams illustrate the system's structural and behavioral design.

### Use Case Diagram
* **Actors**: Customers and Administrators.
* **Key Use Cases**: Registration, Event Browsing, Ticket Reservation, and Event Management (CRUD).

### Class Diagram
* **Core Classes**: `User`, `Customer`, `Admin`, `Event`, `Reservation`, and `NotificationService`.
* **Relationships**: A `User` can have multiple `Reservations`; an `Admin` can manage multiple `Events`.


<img width="872" height="652" alt="ClassDiagram (1)" src="https://github.com/user-attachments/assets/6a0042f8-382d-4924-9945-6230b6b5ce6f" />

### Sequence Diagram: Event Reservation
* **Flow**: Illustrates the step-by-step interaction from the `User` clicking "Register" on the `EventDetailActivity`, through the `FirebaseSDK` transaction logic, to the final confirmation update in `Firestore`.

<img width="1132" height="1406" alt="SequenceDiagram" src="https://github.com/user-attachments/assets/06400fef-7798-47d2-97a7-00ae58d888cc" />
