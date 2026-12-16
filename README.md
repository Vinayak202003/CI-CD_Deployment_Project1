# End-to-End CI/CD Deployment Project on AWS EKS

An end-to-end DevOps project that automates building, containerizing, publishing, and deploying a Maven web application to Amazon EKS, with Kubernetes monitoring using Prometheus and Grafana.

## Project overview

The project demonstrates a CI/CD workflow using Jenkins, Maven, Docker, Docker Hub, Kubernetes, and AWS. Jenkins checks out the application source code, builds it, creates a Docker image, pushes the image to Docker Hub, and updates the Kubernetes Deployment on Amazon EKS.

Prometheus and Grafana were added to collect and visualize Kubernetes metrics.

> **Infrastructure status:** The EKS cluster and monitoring stack used for the demonstration have been deleted after testing to avoid ongoing cloud charges. The configuration and workflow in this repository are project documentation, not a currently running hosted service.

## Architecture

```text
Developer
   |
   v
GitHub (application source)
   |
   v
Jenkins Pipeline
   |
   +--> Git checkout
   |
   +--> Maven build (mvn clean package)
   |
   +--> Docker build
   |
   +--> Push image to Docker Hub
   |
   v
Amazon EKS
   |
   +--> Kubernetes Deployment
   |
   +--> Kubernetes Service (LoadBalancer)
   |
   v
Web application

Monitoring:
Prometheus --> collects Kubernetes metrics
Grafana    --> visualizes metrics in dashboards
```

## Workflow summary

1. **Source control:** Application source code is maintained in GitHub.
2. **CI/CD server:** Jenkins runs the pipeline from a configured Pipeline job.
3. **Checkout:** Jenkins clones the application repository.
4. **Build:** Maven compiles and packages the application using `mvn clean package`.
5. **Containerize:** Docker builds an image using the project's Dockerfile.
6. **Publish:** Jenkins authenticates to Docker Hub using a Jenkins credential and pushes a build-tagged image.
7. **Deploy:** Jenkins updates the `maven-web-app` Kubernetes Deployment with the newly published image.
8. **Verify:** Jenkins waits for the rollout and checks the Pods.
9. **Expose:** A Kubernetes LoadBalancer Service exposes the application.
10. **Monitor:** Prometheus collects cluster metrics and Grafana displays dashboards.

## Technology stack

| Area | Technology | Purpose |
|---|---|---|
| Source control | Git, GitHub | Version control and source repository |
| CI/CD | Jenkins | Pipeline automation |
| Build | Maven | Build and package the Java web application |
| Containerization | Docker | Build application container images |
| Image registry | Docker Hub | Store and distribute images |
| Cloud | AWS EC2, IAM, EKS | Compute, permissions, managed Kubernetes |
| Orchestration | Kubernetes, kubectl | Deploy and manage application containers |
| Packaging | Helm | Install the monitoring stack |
| Monitoring | Prometheus | Collect metrics |
| Visualization | Grafana | Display monitoring dashboards |

## Environment setup

The demonstration used:
- AWS Region: `ap-south-1`
- An Ubuntu EC2 instance for Jenkins
- A separate Ubuntu EC2 instance for EKS administration
- An Amazon EKS cluster named `project1-eks`
- One managed node group
- Jenkins configured with Git, Java, Maven, Docker, AWS CLI, and kubectl
- A Docker Hub repository for application images
- A Jenkins username/password credential with ID `dockerhub-credentials`
- An IAM role and EKS access permissions allowing Jenkins to update the application in the target namespace

Versions and instance sizes can differ when recreating the project. Check current AWS pricing and service availability before provisioning resources.

## Jenkins pipeline

The pipeline is included in [Jenkinsfile](./Jenkinsfile). Its stages are:

- **Checkout:** Clones the application repository.
- **Build:** Runs Maven packaging.
- **Docker Build:** Builds an image tagged with the Jenkins build number.
- **Docker Push:** Logs in using Jenkins credentials and pushes the image.
- **Deploy to EKS:** Updates the Kubernetes Deployment image.
- **Verify Deployment:** Waits for rollout completion and lists Pods.

The pipeline expects:
- Jenkins credential ID: `dockerhub-credentials`
- Jenkins agent with Docker, Maven, AWS CLI, and kubectl installed
- AWS permissions and kubeconfig access to the target EKS cluster
- The Kubernetes Deployment and container name to be `maven-web-app`

Do not put Docker Hub passwords, AWS access keys, kubeconfig files, or other secrets directly in the Jenkinsfile or repository.

## Kubernetes deployment

The application was deployed using a Kubernetes Deployment named `maven-web-app`. A Service of type `LoadBalancer` routed external HTTP traffic to the application's container port.

Useful inspection commands:

```bash
kubectl get nodes
kubectl get deployments
kubectl get pods
kubectl get services
kubectl rollout status deployment/maven-web-app
```

## Monitoring with Prometheus and Grafana

The monitoring stack was installed with the Prometheus Community `kube-prometheus-stack` Helm chart. A lightweight values file used for the demonstration is included as [monitoring-values.yaml](./monitoring-values.yaml).

The setup disabled Alertmanager and selected control-plane components not available for scraping in this environment, used short Prometheus retention, and set resource requests and limits to reduce resource consumption.

Grafana was accessed through a temporary kubectl port-forward during the demonstration. Publicly exposing Grafana should be avoided unless protected by appropriate authentication, TLS, network restrictions, and a secure ingress design.

## Challenges and solutions

| Challenge | What was learned / how it was addressed |
|---|---|
| Jenkins access to EKS | Configure IAM permissions, EKS access entry, and kubeconfig for the Jenkins service account. |
| Docker Hub authentication | Store credentials in Jenkins Credentials and use them in the pipeline rather than hard-coding secrets. |
| Application deployment updates | Use `kubectl set image` and verify with `kubectl rollout status`. |
| Kubernetes application access | Use a LoadBalancer Service and verify the service endpoint and application port. |
| Grafana access | Use port-forwarding for temporary access and check Pod health/logs when connections reset. |
| Limited compute resources and cloud budget | Use resource requests/limits, a lightweight monitoring configuration, and delete demonstration infrastructure after use. |

## Project outcome

- Built an automated CI/CD pipeline from source checkout to Kubernetes deployment.
- Packaged the application as a Docker image and published it to Docker Hub.
- Deployed the application to Amazon EKS and exposed it through a Kubernetes LoadBalancer Service.
- Installed Prometheus and Grafana and viewed Kubernetes metrics in Grafana dashboards.
- Practiced AWS IAM, EKS access configuration, Kubernetes operations, Helm, and cloud resource cleanup.

## Recreating the project

1. Prepare AWS networking and an EKS cluster with a managed node group.
2. Prepare a Jenkins host with the required tools and IAM/EKS permissions.
3. Configure the Docker Hub credential in Jenkins using the ID expected by the Jenkinsfile.
4. Ensure the application repository contains a working Maven project and Dockerfile.
5. Create the Kubernetes Deployment and Service in the target cluster.
6. Create a Jenkins Pipeline job that uses this repository's Jenkinsfile (adjust the application repository URL if needed).
7. Run the pipeline and verify the deployment.
8. Install the monitoring chart using the supplied values file and inspect Grafana dashboards.
9. Delete cloud resources when finished to avoid unnecessary charges.

## Screenshots

Add your own screenshots in a `screenshots/` directory and link them here. Suggested evidence:
- Jenkins successful pipeline stages
- Docker Hub image tag
- Kubernetes Pods and Service
- Application running in the browser
- Grafana Kubernetes dashboard

## Repository contents

- `README.md` — project overview and implementation guide
- `Jenkinsfile` — CI/CD pipeline
- `monitoring-values.yaml` — Helm values for the monitoring stack

## Security and cost notes

This is a learning project, not a production-ready reference architecture. Restrict inbound access to administrative ports, never commit secrets, use least-privilege IAM, and protect monitoring endpoints. EKS, EC2, load balancers, storage, and data transfer may incur charges; verify and remove resources that are no longer needed.
