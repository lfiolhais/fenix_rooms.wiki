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
endpoints are provided to the server/client. The server supports the call of
REST endpoints through HTTP. For example, an HTTP call to a GET endpoint will
have the same response as the GET request. The communication performed between
all tiers uses JSON as the message format.

The presentation logic resides only in the client, the application logic is in
the server, which is stateless, and the data logic is in the database server.

# User Interface
The user interface uses the standard in web development, HTML, CSS and
Javascript. The client has 4 pages that can be used which will be described
below.

## Browser
The client consists of four web pages: a login page, an admin page, a checkin
page and a checkout page (Figure 2). Cookies are used in order to pass
parameters to different pages.

![Full Website page](full_site.png)

The index or root page is the login page. Upon typing a username and clicking
the button, the client will try to send a POST request to the `api/create_user/`
endpoint to create a new User in the application. However, if the username is
"admin" or simply "0" then the user is redirected directly to the admin page.
Otherwise, either a 200 Ok is received from the server signalling that the user
was created successfully and logged in, or receive a 409 Conflict which means
that the user already exists and should login. In both cases the user is
redirected to the checkin page. The cookie parameter `userId` is set to the
value provided by the database.

![Login page](login.png)

The admin page is where an administrator will be able to make rooms available to
students. All the content of the page is dynamic. The first box shows all campi,
which means sending a GET request to the server on the `api/spaces` endpoint.
After this, the information is presented to the user through the use of select
html divisions and upon user input a request is sent with the `id` of the space
the user selected (another GET request is sent now to the `/id/<id:int>`). This
process will repeat itself with each new user input until a room is found that
the admin can make available.

![Admin page](admin.png)

Upon reaching the checkin page it is asserted that the user passed through the login
system by checking the contents of the cookie. If this cookie has a parameter
`userId` then it is considered valid and will allow the user to try to check
into a room (at the database level the verification is performed when receiving
the request).

As the page is loading a GET request is sent to the server on the `api/rooms`
endpoint that will return the rooms the admin has made available. They are
presented to the user with the help of HTML radio buttons, and the occupation
percentage for every room. After the user selects a room he can click on the
check-in button in order to proceed with the check-in. A POST request is sent to
the endpoint `api/check_in`. If both the `user_id`, `room_id` are valid and the
room still has space then the user will be able to check into the room. The
cookie `roomId` parameter is set so that a user is able to check-out and know if
he has checked in or not.

![CheckIn page](checkin.png)

In the checkout page the usernames of the users that are checked into the same room as
the user are presented. A button is available that, upon clicking, will send a
DELETE request to the `api/check_out` end point, thus performing a check-out.

![Checkout page](checkout.png)
