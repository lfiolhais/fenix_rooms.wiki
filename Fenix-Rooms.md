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

For the User Interface we have used the standard in web development, HTML, CSS and Javascript. Our client has four pages that can be used and we will describe them below.

## Browser & Client

Our client consists of four web pages: a login page, a admin page, a checkin page and a checkout page. In a quick analysis we can see the simple logic in full website page. We will make use of cookies in order to pass parameters to different pages.

![Full Website page](full_site.png)

The index or root page is the login page. Upon typing a username and clicking the button the client will try to send a POST request to the `api/create_user/` endpoint to create a new User in the application. If the username however is "admin" or simply "0" then we redirect the user directly to the admin page, if the username is not this we will either receive a 200 Ok from the server signalling that we were able to create the user and login or receive a 409 Conflict which means that the user already exists and we can proceed to the login and redirect the user to the checkin page. We will also set the cookie parameter `userId` to the value provided by the database.

![Login page](login.png)

The admin page is where an administrator will be able to make rooms available to students. All the content of the page is dynamic. We start by asking for the campi, this means sending a GET request to the server on the `api/spaces` endpoint. After this we present the information to the user through the use of select html divisions and upon user input we will send a request with the `id` of the space the user selected and send another GET request now to the `/id/<id:int>`, this will repeat with each new user input until we find what is considered a room that the admin can make available, a room with capacity.

![Admin page](admin.png)

Upon reaching the checkin page we make sure that the user passed through the login system by checking the contents of the cookie. If this cookie has a parameter `userId` then we consider it valid and will allow the user to try to check into a room (at the database level we will confirm this when receiving the request).

As the page is loading we will perform a GET request to the server on the `api/rooms` endpoint that will return the rooms the admin has made available. We present them to the user with the help of html radio buttons, here we also provide the information of the occupation percentage for every room. After the user selects a room he can click on the check in button in order to proceed with the check in. We send a POST request to the endpoint `api/check_in` If both the `user_id`, `room_id` are valid and the room still has space then the user will be able to check into the room. We also set the cookie `roomId` parameter so that we can later checkout a user and know if he has checked in or not.

![CheckIn page](checkin.png)

In the checkout page we present the usernames of the users that are checked in to the same room as the user. We also have a button that upon clicking will send a DELETE request to the `api/check_out` end point.

![Checkout page](checkout.png)
