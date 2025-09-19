# AWS CI/CD Pipeline with Java + Tomcat

This project demonstrates a Java web app deployed on **Tomcat** using **Maven**, **Docker**, and **GitHub Actions**.

## Includes
- Java Servlet + JSP web app (`HelloServlet` + `index.jsp`)
- Maven build → WAR file
- Dockerfile → builds Tomcat image with WAR deployed
- GitHub Actions → CI/CD pipeline that builds & pushes Docker image

## Run locally
1. Build WAR:

2. Build Docker image:

[200~3. Run container:
~3. Run container:

4. Open in browser:
- Home page → http://localhost:8080/ci-cd-demo
- Servlet → http://localhost:8080/ci-cd-demo/hello

## CI/CD
- On every push to `main`, GitHub Actions builds the app and pushes a Docker image.
- Add repo secrets:
- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`
Update: Testing CI/CD pipeline run
