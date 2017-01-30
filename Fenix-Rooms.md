# Introduction
Fenix Rooms is a room management web service for IST using the `FenixEDU` Spaces
API. The service allows an administrator to add rooms to the service to be used
by students. Students are shown a list of available rooms and are able to
check-in/out of a particular room.

# System Architecture
The system uses a three tiered system with three layers as shown by the
following image.

![System Architecture](system-architecture.png)

The server and database are separate so that the system has increased
modularity. The database/server can be replaced as long as the same REST
endpoints are provided to the server/client. The server supports the the call of
REST endpoints through HTTP. For example, an HTTP call to a GET endpoint will
have the same response as the GET request. The communication performed between
all tiers uses JSON as the message format.

The presentation logic resides only in the client, the application logic is in
the server, which is stateless, and the data logic is in the database server.

# User Interface

For the User Interface we have used the standard in web development, HTML, CSS and Javascript. Our client has 4 pages that can be used and we will describe them below.

## Browser & Client

![Full Website page](full_website.png)

The index or root page is the page to ask for a Login
![Login page](login.png)

![Admin page](admin.png)

![CheckIn page](checkin.png)

![Checkout page](checkout.png)
