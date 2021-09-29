# Admin panel
We decided to use django as a service for admin panel because it has the most customizable and useful admin panel. We will add mock-data generation in this service in the future.

# Nginx
In the current configuration, nginx serve static files from django admin and act as proxy-server for it. But it'll change in the future (for the security reason).

# PostgreSQL
We created separate Dockerfile for db and sql scheme file. The reason of that is that we want to create or db as container starts. And we want upload this configuration to the docker hub.