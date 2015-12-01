Build the images:
Clone the repo and enter to `mapper` directory, then build the postgres image:
```
docker build -t pg .
```
Enteer to `shiny_debian` directory, and build the image for the shiny server (and the app):
```
cd shiny_debian
docker build -t app .
```