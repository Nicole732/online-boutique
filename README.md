## Application Repository
This is a simplified version of cloud-first microservices open source application from [Google](https://github.com/GoogleCloudPlatform/microservices-demo). It's an e-commerce app to showcase deployment of realistic app.
The application is a web-based e-commerce app where users can browse items, add them to the cart, and purchase them.

### Architecture
Online Boutique is composed of 11 microservices written in different languages that talk to each other.

![online-boutigue-architecture](architecture-diagram-online-boutique.png)



### Use
This application is used as Application code for the for the following projects:
- [GitOps: Use of ArgoCD for Continuous Deployment in EKS of a microservice application]https://github.com/Nicole732/online-boutique-gitops 

## Continuous Integration (CI)
Here we configure a Continuous Integration (CI) pipeline for this application. 
This CI is a full DevSecops CI with security scans that runs functional tests, performs security tests (Gitleaks, Njscan, Semgrep and Retire.js), imports findings, build and pushes image, and scans the image.