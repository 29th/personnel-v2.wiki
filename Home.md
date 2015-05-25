Personnel is the system used to manage the [29th Infantry Division](http://29th.org) and contains several repositories:

* [personnel](https://github.com/29th/personnel) - Central repo for issues, documentation, and installation scripts
* [personnel-api](https://github.com/29th/personnel-api) - Back-end API used to interact with the personnel database and power clients such as `personnel-app`
* [personnel-app](https://github.com/29th/personnel-app) - Front-end client for user interaction with the personnel system
* [vanilla](https://github.com/29th/vanilla) - A fork of [Vanilla](https://github.com/vanilla/vanilla), the open-source forum

# How it works
![Architecture Diagram](http://i.imgur.com/fcXWd1T.png)

The personnel system contains several components:

* A forum, which exists completely independently of the personnel system 
* An API, which handles authentication, interactions with the personnel and forum databases, etc.
* A client-side web application, providing a GUI for users to interact with the API
* An admin site, a temporary way to edit the database for record types that have not been built into the application/API yet
