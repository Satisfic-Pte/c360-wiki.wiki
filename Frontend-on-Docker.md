
### Build and run the fontend in Docker

**Docker build command**

`docker build -t frontend-product-poc-image .`

**Docker run command**

`docker run --name frontend-product-poc-container -d -p 8888:80 frontend-product-poc-image`

**Serve the website from docker**

`Link to access: http://localhost:8888/`