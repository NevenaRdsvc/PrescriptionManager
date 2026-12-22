# PrescriptionManager

A client-server desktop application for managing patients, medications and medical prescriptions, built with **C#**, **.NET 8**, **Windows Forms** and **SQL Server**.

Doctors sign in through a desktop client, which talks to a separate server application over **TCP sockets**. The client never accesses the database directly: every action is sent to the server as a request, processed there inside a database transaction, and answered with a response.

> The user interface and the domain model are in Serbian. See the [glossary](#glossary) for translations.

## Features

- **Authentication:** doctors sign in with a username and password
- **Patients:** add, view, update and delete patients, and search by national ID number (JMBG)
- **Prescriptions:** create prescriptions with multiple items, each with a medication, dosage and instructions; search by issue date; edit details and add or remove items
- **Medications:** add medications with type, batch, price and manufacturer
- **Hospitals:** add hospitals
- **Server control panel:** start and stop the server from a simple UI
- **Multiple clients:** the server handles each connected client on its own thread

## Tech stack

| Area | Technology |
| --- | --- |
| Language and runtime | C#, .NET 8 |
| User interface | Windows Forms |
| Communication | TCP sockets, JSON (`System.Text.Json`) |
| Database | Microsoft SQL Server |
| Data access | ADO.NET (`Microsoft.Data.SqlClient`) |


### Projects

| Project | Responsibility |
| --- | --- |
| `Klijent` | Client application: forms, GUI controllers, input validation, session and server communication |
| `Server` | Accepts client connections and routes each request to the matching operation |
| `SistemskeOperacije` | Business logic, with one class per use case |
| `DBBroker` | Database connection, transactions and the generic repository |
| `Zajednicki` | Code shared by client and server: domain classes and the request/response contract |

### How a request is processed

1. A GUI controller validates the input and creates a request (`Zahtev`) containing an operation type and data.
2. The client serializes the request to JSON and sends it over a TCP socket.
3. On the server, `ClientHandler` reads the request and calls `Kontroler`.
4. `Kontroler` runs the matching system operation inside a database transaction.
5. The transaction is committed, or rolled back if an error occurs.
6. The server returns a response (`Odgovor`) with a success flag, a message and any requested data.

### Design patterns

- **Template Method:** `OpstaSO` defines the shared flow of every operation (open connection, begin transaction, execute, commit or roll back, close), while subclasses implement only their own logic
- **Generic Repository:** one repository handles all entities through the `IEntity` interface
- **Singleton:** used for the server controller, the client connection and the user session
- **Separated GUI controllers:** UI logic is kept out of the forms themselves


## Glossary

| Serbian | English |
| --- | --- |
| Klijent | Client |
| Zajednički | Shared |
| Sistemske operacije | System operations |
| Zahtev / Odgovor | Request / Response |
| Lekar | Doctor |
| Pacijent | Patient |
| Recept | Prescription |
| Stavka recepta | Prescription item |
| Lek | Medication |
| Doza | Dosage |
| Bolnica | Hospital |
| Mesto | Place |
| Zaposlenje | Employment |

