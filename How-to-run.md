Build the images:
Clone the repo and enter to `mapper` directory, then build the postgres image:
```
docker build -t pg .
```
Enteer to `shiny_debian` directory, and build the image for the shiny app:
```
cd shiny_debian
docker build -t app .
```

Start de containers:
```
docker run --name pg -e POSTGRES_PASSWORD=helloNSA -p 5432:5432 -p 5000:5000 -d pg
docker run --name app -it --link pg:postgres -p 3838:3838 app
```

Test the web service:

```
curl -i -H "Content-Type: application/json;charset=UTF-8" -X POST -d {} http://192.168.99.100:5000/store
```

If you receive something like this:
```
HTTP/1.0 200 OK
Content-Type: text/html; charset=utf-8
Content-Length: 8
Server: Werkzeug/0.11.2 Python/2.7.9
Date: Tue, 01 Dec 2015 22:02:09 GMT

success
```

the app is running OK.