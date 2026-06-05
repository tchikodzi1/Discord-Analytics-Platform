# Discord-Analytics-Platform
A self-hosted Discord analytics platform that logs messages and user activity across multiple servers, stores events in PostgreSQL, and exposes server statistics through a REST API — all deployable locally via Docker.

Overview
This platform consists of two core components:

Discord Bot — A C# bot built with Discord.Net that listens to events across multiple Discord servers and persists them to a PostgreSQL database.
Analytics API — An ASP.NET Core REST API that queries the database and exposes aggregated stats such as message counts and active user metrics.


Features

Multi-server Discord event ingestion (messages, user activity)
Persistent storage of thousands of events in PostgreSQL
REST API endpoints for Discord server statistics:

Message counts (per server, per channel, per user)
Active user tracking


Fully containerized with Docker Compose for local deployment
