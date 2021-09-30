# Admin panel
We decided to use Django as a service for the admin panel because it has the most customizable and useful admin panel. ~~We will add mock-data generation in this service in the future.~~

To generate mock data run `python manage.py gen_data`
***


# Nginx
In the current configuration, Nginx serves static files from Django admin and acts as a proxy server for it. But it'll change in the future (for security reasons).

# PostgreSQL
We created a separate Dockerfile for the DB and SQL scheme files. The reason for that is that we want to create or DB as the container starts. And we want to upload this configuration to the docker hub.