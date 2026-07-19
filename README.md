# Mini Project Advanced Configuration Management with Kustomize and AWS

## Advanced Configuration Management with Kustomize and AWS 

This project aims to deepen the understanding of using Kustomize in Kubernetes, focusing on CI/CD integration, handling complex configurations, and best practices.

For this advanced project on Configuration Management with Kustomize, focusing on CI/CD integration, complex configurations, and best practices, the following technical prerequisites are essential. Each item includes a description and links for installation and documentation.


### Why is this Project relevant?

Think of this advanced Kustomize Project as learning to conduct a symphony orchestra. In the beginning stages, you learn how to play individual instruments (basic Kubernetes objects and Kustomize configurations). As you progress, you're now learning how to conduct the entire orchestra (managing complex configurations and automating deployments with CI/CD pipelines).Just like how a conductor ensures each section of the orchestra works in harmony to create a beautiful symphony, you'll learn to orchestrate various components of Kubernetes to work seamlessly together. Integrating Kustomize into CI/CD Pipelines is like conducting the orchestra through a complex musical piece, ensuring each note (configuration change) is played at the right time and in harmony with the others. This advanced course helps you transform from a musician into a conductor, mastering the art of Kubernetes configuration management in sophisticated and automated environments.


## Pre-requisites

1. Basic Understanding of Kubernetes and Kustomize:

    - Description: Knowledge of Kubernetes fundamentals and Kustomize.
    - Resources: [Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/) [Kustomize Introduction](https://kubectl.docs.kubernetes.io/guides/introduction/kustomize/).

2.   Kustomize Installation:

    - Description: Tool for customizing Kubernetes configurations.

    - Installation Guide: [Install Kustomize](https://kubectl.docs.kubernetes.io/installation/kustomize/)

    - Documentation: [Kustomize GitHub Repository](https://github.com/kubernetes-sigs/kustomize)


3.   Docker Installation:

     - Description: For running containerized applications.

     - Installation Guide: [Install Docker](https://docs.docker.com/get-started/get-docker/)

     - Documentation: [Docker Documentation](https://docs.docker.com/)


4.   Kubernetes Command-Line Tool (kubectl):

    - Description: To interact with Kubernetes clusters.

    - Installation Guide: [Install and Set Up kubectl](https://kubernetes.io/docs/tasks/tools/)

    - Documentation: [kubectl Overview](https://kubernetes.io/docs/reference/kubectl/)



5. AWS CLI Installation:

    - Description: To interact with Amazon Web Services.

    - Installation Guide: [Installing the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).

    - Documentation: [AWS CLI Documentation](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html).


6.   Amazon EKS Setup:

    - Description: For deploying to Amazon Elastic Kubernetes Services.

    - User Guide: [Amazon EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html).


7. CI/CD Platform Setup:

    - Options: Jenkins, GitHub Actions, or AWS CodePipeline.

    - Resources: [Jenkins](https://www.jenkins.io/doc/book/installing/) [GitHub Actions Documentation](https://docs.github.com/en/actions)



8.   Code Editor:

    - Description: For writing and editing configuration files.

    - Recommended Editor: [Visual studio Code](https://code.visualstudio.com/).

    - Extensions: Kubernetes and YAML extensions.


9.   Internet Connection:

    - Description: For accessing online resources and documentation.


10. GitHub Account (Optional):

     - Description: For version controlling configurations.

     - Sign Up: [GitHub](https://github.com/)


11.  A Computer with Adequate Resources:

    - Description: Sufficient computational resources, especially if managing local Kubernetes clusters or Docker.



### Lesson 4.1: Integrating  Kustomize into CI/CD Pipelines

**Objective:** Gain hands-on experience in automating kubernetes configuration management using kustomize integrated into GitHub Actions CI/CD workflow.


1. Setting Up GitHub Actions:

     1. GitHub Repository:

        - Ensure you have a GitHub repository for your kubernetes project with kustomize configurations.

        - Example repository structure:

```
.github/workflows/
base/
overlays/
```

2. GitHub Actions Workflow:

    - Create a workflow file in your repository: `.github/workflows/main.yml`.

```
name: Deploy with Kustomize

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v2

      - name: Set up Kubectl
        uses: azure/setup-kubectl@v1

      - name: Set up Kustomize
        uses: sammyCHY/setup-kustomize@v1

      - name: Deploy to Kubernetes
        run: |
          kubectl apply -k ./overlays/prod/
```


2. Configuring the CI/CD Pipeline:

1. Workflow Definition:

    - Start by defining the name of the workflow and the trigger event (e.g., Push to the main branch).

    - Example: 


```
name: Deploy with Kustomize
on:
  push:
    branches:
    - main
```

2. Defining Jobs:

    - Define a job named `deploy` that runs on an Ubuntu latest environment.
```
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
```

3. Checking Out Code:

    - Use the `actions/checkout@v2` action to check out your code to the GitHub Actions runner.

    - Example:

```
- name: Checkout
  uses: actions/checkout@v2
```


4.   Setting Up Kubectl and Kustomize:

    - Set up `kubectl` and `kustomize` using respective GitHub Actions.

    - Example:

```
- name: Set up Kubectl
  uses: azure/setup-kubectl@v1
- name: Set up Kustomize
  uses: imranismail/setup-kustomize@v1
```


5.   Applying Kustomize Configuration:

    - Apply the Kustomize configuration to your Kubernetes cluster.

    - Ensure your GitHub Actions runner is configured to communicate with your Kubernetes cluster.

    - Example:
```
- name: Deploy to Kubernetes
  run: |
    kubectl apply -k ./overlays/production/
```

Now your YAML file should look something like this:

```
# Example for GitHub Actions
name: Deploy with Kustomize
on:
  push:
    branches:
    - main
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - name: Checkout
      uses: actions/checkout@v2
    - name: Set up Kubectl
      uses: azure/setup-kubectl@v1
    - name: Set up Kustomize
      uses: imranismail/setup-kustomize@v1
    - name: Deploy to Kubernetes
      run: |
        kubectl apply -k ./overlays/production/
```

The command below is a sample for creation EKS cluster.

```
eksctl create cluster \
  --name kustomize-cluster \
  --region us-east-1 \
  --nodes 2 \
  --node-type t3.medium \
  --managed
```

![The Image below shows the eks cluster created](image/eks-cluster-created.png)


![The Image below shows the eks cluster created](image/eks-cluster-created1.png)


- Note: Ensure your CI/CD platform has access to your Kubernetes cluster.

Below are the process to configure the instruction above.

In the GitHub repository:

1. Open Settings.
2. Click Secrets and Variables --> Actions.
3. Add these repository secrets: eg

| Secret Name             | Example             |
| ----------------------- | ------------------- |
| `AWS_ACCESS_KEY_ID`     | `AKIA...`           |
| `AWS_SECRET_ACCESS_KEY` | `xxxxxxxx`          |
| `AWS_REGION`            | `us-east-1`         |
| `EKS_CLUSTER_NAME`      | `kustomize-cluster` |

![The Image here shows the configuration of the CI/CD access to the Kubernetes cluster](image/secret-configuration.png)


After that configure it in the `main.yaml` github action workflow.

```
- name: Configure AWS Credentials
  uses: aws-actions/configure-aws-credentials@v4
  with:
    aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
    aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    aws-region: ${{ secrets.AWS_REGION }}
```


3. Testing the CI/CD Pipeline:

1.  Make Configuration Changes:

    - Modify a kustomize configuration in your repository, such as changing the replicate count in an overlay.

2.   Command and Push Changes:

     - Commit your changes to the repository and push them to the main branch.

     - Example commands.

```
git add .
git commit -m "Update Kustomize configuration"
git push origin main
```

3. Observe Pipeline Execution:

    - Go to the `Actions` tab in your GitHub repository.

    - You should see the workflow running. Click on the workflow run to view the details and logs.

    - Verify that the changes have been successfully applied to your Kubernetes cluster.


4.   Advanced Steps (Optional):

1. Adding Environment Variables:

    - Configure environment variables or secrets in GitHub Actions for sensitive data like cluster credentials.

2.  Enhanced Workflow Triggers:

    - Customize the trigger for the workflow to run on pull requests, specific paths, or even tags.


## Lesson 4.2: Handling Complex Configurations 

**Objective:** Explore strategies for managing large-scale and complex kubernetes configurations.

**Tasks and Detailed Steps:**

1.  Organize Configuration Structure:

    - Structure your project to handle multiple applications or services.

    - Use a hierarchical directory structure to organize configurations (e.g., by application, environment).

2.   Use of Kustomize Features:

     - Implement features like overlays, patches, and generators to manage variations across environments or applications.


## Lesson 4.3: Best Practices and Tips

**Objective:** Acquire a deeper understanding of the best practices in Kubernetes configurations management using kustomize, particularly focusing on performance optimization, avoiding common pitfalls, and utilizing community resources effectively, especially in an AWS environment.


1. Performance Optimization:

    1. Implementing Caching in CI/CD Pipelines:

        - Use caching mechanisms provided by your CI/CD tool (e.g., GitHub Actions or AWS CodePipeline) to cache Docker layers or dependencies.

        - For GitHub Actions, use the `actions/cache` action.

        - For AWS CodePipeline, consider using Amazon S3 for caching artifacts.

        - Example:

```
- name: Cache Docker layers
  uses: actions/cache@v2
  with:
    path: /tmp/.buildx-cache
    key: ${{" runner.os "}}-buildx-${{" github.sha "}}
    restore-keys: |
      ${{" runner.os "}}-buildx-
```

2.   Optimizing Kustomize Configurations:

    - Break down large kustomize configurations into smaller, manageable units.

    - Use base and overlay structures effectively to reuse components.

    - Regularly review and refactor configurations for improvements.

2.   Avoiding Common Pitfalls:

    1. Using ConfigMaps and Secrets Dynamic Values:

        - Avoid hardcoding values like image tags or environment-specific settings.

        - Use `ConfigMap` and `Secret` generations in Kustomize to manage these values.

        - Encrypt sensitive data using tools like AWS Key Management Service (KMS) when storing in Secrets.

Example: Creating a `ConfigMap` Generator:

   - In your `kustomization.yaml` file, you can define a `configMapGenerator` which creates a `Configmap` from literal values or files.

```
# kustomization.yaml
configMapGenerator:
- name: my-app-config
  literals:
    - app_name=MyKustomizeApp
    - log_level=debug
```

   - This configuration creates a `ConfigMap` named `my-app-config` with two key-value pairs: `app_name` and `log_level`.

Example: Using ConfigMap in Resources:

   - You can reference  this `ConfigMap` in your Kubernetes resources manifests (like a Deployment) to inject these configuration values.

```
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  template:
    spec:
      containers:
        - name: app-container
          image: myapp:latest
          envFrom:
            - configMapRef:
                name: my-app-config
```

   - This example shows a deployment where the `ConfigMap` is used to set environment variables in the container.

Example: Using secret Generator in kustomize:

   - Similarly, define a `secretGenerator` in `kustomization.yaml` . Note that literal values for secrets should be base64 encoded or sourced from files for better security.

```
# kustomization.yaml
secretGenerator:
- name: my-app-secret
  literals:
    - username=admin
    - password=VGhpc0lzU2VjcmV0IQ==  # base64 encoded value
```

   - This configuration creates a `secret` named `my-app-secret` with username and password data.


**Example: Using Secret in Resources:** 

   - Reference the `secret` in your Kubernetes resources manifests.

```
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  template:
    spec:
      containers:
        - name: app-container
          image: myapp:latest
          envFrom:
            - secretRef:
                name: my-app-secret
```

   - This deployment uses the `secret` to inject sensitive configuration data into the container environment.

In both examples, kustomize generates the respective `ConfigMap` and `secret` resources when applying the configuration, thereby separating the configuration management from the resources definitions. This approach enhances maintainability, security, and flexibility in your Kubernetes applications.

2. Careful Management of Updates:

    - Implement a review process for changes in configurations.

    - Use GitOps practices for version controlling and reviewing changes before applying them.

    - Test changes in a staging environment before applying them to production.

3. Leveraging Community Resources:

    1. Engage with Community Forums:

        - Participate in discussions on platforms like `Stack Overflow` and `Kubernetes Slack`.

        - Share experience, ask questions, and learn from community insights.

    2.   Continuous Learning:

        - Stay updated with the latest Kustomize features and practices by regularly visiting the [Kustomize Documentation](https://kubectl.docs.kubernetes.io/).

    
    Using AWS:

    1. Deploying with Amazon EKS:

        - Use Amazon EKS for a managed kubernetes experience.

        - Set up EKS using `eksctl` or the AWS Management Console.

        - Ensure AWS CLI is correctly configured for EKS cluster access.

2. Integrating AWS codePipeline for CI/CD:

    - Utilize AWS CodePipeline for a seamless CI/CD experience with AWS services.

    - Configuration CodePipeline to use kustomize for deployment steps.

    - Integrate other AWS service like CodeCommit, CodeBuild, and CodeDeploy as needed.
    

  ![The Image shows the CICD using Github Action deployed successfully](image/deployed-cicd-github-action.png)


  ![The Image shows the running pods in eks cluster](image/deployed-and-running.png)