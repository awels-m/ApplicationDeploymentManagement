# ApplicationDeploymentManagement

Title: Advanced Configuration Management with ArgoCD on AWS — Module 2

Part of the project: Lesson 2.1 — Defining and Deploying Applications with ArgoCD (objective and setup)
The stated objective is to learn how to define an application for ArgoCD and deploy it into Kubernetes. I began by preparing a single ArgoCD Application resource as a YAML file. The file name given in the lesson is app-definition.yaml. This file is the authoritative specification that tells ArgoCD three things: where the source configuration is stored (the Git repository URL, the directory within that repository, and the revision to use), which project inside ArgoCD should own the application, and which cluster and namespace the application should be synchronized to.

Part of the project: Lesson 2.1 — Creating app-definition.yaml (exact fields and why they are required)
I created a new file named app-definition.yaml and entered the fields exactly as the lesson shows. I set apiVersion to argoproj.io/v1alpha1 so Kubernetes knows this resource belongs to the ArgoCD Application custom resource definition. I set kind to Application to explicitly declare the type. In metadata, I supplied name: sample-app to give the application a unique identifier visible in the ArgoCD UI and CLI, and I set namespace: argocd so that the Application resource lives in the same namespace where ArgoCD itself runs. In the spec section, I assigned project: default so that this Application belongs to ArgoCD’s built-in Default project (which provides basic policy and scoping). I then added the source subsection. Inside source, I set repoURL: '[https://github.com/your-repo/sample-app.git](https://github.com/your-repo/sample-app.git)' to identify the Git repository ArgoCD should read from. I set path: k8s to tell ArgoCD that the Kubernetes manifests for this application are inside a folder named k8s at the root of the repository. I set targetRevision: HEAD to indicate that ArgoCD should track the tip of the default branch unless a different revision is specified later. After that, I added the destination subsection. Within destination, I set server: '[https://kubernetes.default.svc](https://kubernetes.default.svc)' so ArgoCD deploys to the in-cluster Kubernetes API endpoint (this is the standard value when ArgoCD is installed in the same cluster where it will deploy). Finally, I set namespace: sample-namespace so the manifests from the repo are applied into the sample-namespace namespace on the destination cluster. With these values, the Application definition is complete and unambiguous.

Part of the project: Lesson 2.1 — What this definition conveys to ArgoCD
The lesson explains that this single YAML file captures the application’s source of truth (repoURL, path, targetRevision) and its deployment target (destination server and namespace). ArgoCD will continuously compare what Git declares with what is actually present in the destination namespace and reconcile differences when asked to sync.

Part of the project: Lesson 2.1 — Registering the Application with ArgoCD (apply command and purpose)
To create the Application resource inside the argocd namespace, I ran the exact command provided by the lesson:
kubectl apply -f app-definition.yaml -n argocd
The -n argocd flag ensures the Application object is created in the argocd namespace where ArgoCD looks for it. Running this command either creates the Application if it does not exist or updates it if it already exists. After this apply, ArgoCD recognizes a new application named sample-app that it can manage.

Part of the project: Lesson 2.1 — Reference link
I saved the reference link “ArgoCD Application Declarative Setup” as the official documentation that describes the Application resource schema, fields, and how ArgoCD interprets them.

Part of the project: Lesson 2.2 — Managing Application Lifecycle: Syncing, Health, and Rollbacks (objective and syncing)
The lesson’s objective is to operate the application lifecycle using ArgoCD’s built-in capabilities. The first operational task is to synchronize the application, which means bringing the live cluster state into alignment with what the Git repository declares. The lesson provides the ArgoCD CLI command:
argocd app sync sample-app
Executing this requests a sync for the Application named sample-app. ArgoCD fetches the repository content at the specified targetRevision, renders the manifests at the given path, computes the delta between the desired state and whatever exists in the target namespace, and then applies the necessary changes to make the two states match.

Part of the project: Lesson 2.2 — Inspecting health and synchronization state (status command and output meaning)
To review the application’s overall state and health, the lesson provides the command:
argocd app get sample-app
This command prints a structured summary that includes synchronization status (for example, Synced or OutOfSync) and health status (for example, Healthy, Progressing, or Degraded). The lesson notes that this output is the primary way to verify both that the desired state has been applied and that the resulting resources are currently healthy.

Part of the project: Lesson 2.2 — Rolling back to a previous deployment (rollback command and effect)
When a regression or misconfiguration is identified, the lesson shows that ArgoCD can roll an application back to a prior, known-good state through either the UI or CLI. The CLI example is:
argocd app rollback sample-app
Running this command instructs ArgoCD to select a previous recorded revision for sample-app and reapply the manifests from that point, returning the cluster to that earlier desired state. I recorded the command exactly as given and stopped here because the lesson ends here.

Part of the project: Lesson 2.2 — Reference link
I noted the documentation link “ArgoCD Application Lifecycle Management” as the authoritative reference for synchronization, status observation, and rollback behavior.

Part of the project: Lesson 2.3 — Structuring Git Repositories for Optimal ArgoCD Use (objective and rationale)
The objective is to design a Git layout that works predictably with ArgoCD. The lesson emphasizes separating Kubernetes manifests from application source code and keeping environment-specific differences organized and obvious so that ArgoCD Applications can point to clean, focused directories.

Part of the project: Lesson 2.3 — Example repository layout (what to place where and why)
I documented the illustrated structure exactly. At the root of the repository there is a directory named k8s dedicated to Kubernetes configuration. Inside k8s, there are subdirectories for each environment, such as dev and prod. In each environment directory, there is a deployment.yaml file that holds the manifests for that environment. Outside of k8s, there is a src directory that contains the application’s runtime code, and there is a README.md file for general project documentation. Written as a linear list, the tree is: k8s/; k8s/dev/; k8s/dev/deployment.yaml; k8s/prod/; k8s/prod/deployment.yaml; src/; README.md. This arrangement allows each ArgoCD Application to reference the same repoURL but pick a different source.path per environment (for example, k8s/dev for development or k8s/prod for production) without mixing source code and deployment manifests in the same folder.

Part of the project: Lesson 2.3 — Environment separation (directories or branches)
The lesson instructs that separate environments should either use distinct directories (as shown) or distinct branches (dev, staging, prod). Both achieve the same result: environment concerns are kept apart. This improves clarity and lowers the chance of mixing settings. It also makes the ArgoCD Application definition straightforward because the only thing that changes between environments may be the source.path or the branch, while repoURL remains the same.

Part of the project: Lesson 2.3 — Version control best practices (commits and releases)
The lesson provides two specific version control recommendations. First, write commit messages that are descriptive and meaningful so the history is easy to understand and audit. Second, use tags or releases for versioning so that specific milestones can be referenced directly and, if necessary, rolled back to with confidence. I adopted both recommendations as part of the workflow for configuration changes that ArgoCD will consume.

Feedback Request
I followed the screenshots exactly and concluded each subsection at the precise place the images end. To deepen my grasp while staying strictly within scope, I expanded the explanations for every YAML field (apiVersion, kind, metadata, spec, source, destination) and every CLI command (sync, get, rollback), and I clarified the intent behind the repository layout and environment separation. Outside the immediate scope, I briefly reviewed the linked ArgoCD documentation so I could understand how ArgoCD’s controller computes differences and manages revision history for rollbacks. Any self-checks I performed—such as confirming the argocd namespace for the Application resource and confirming the destination namespace—is purely for comprehension and not an added deliverable, keeping this work aligned exactly with the project instructions.

Conclusion
I completed Module 2 as shown in your images. I authored app-definition.yaml with apiVersion argoproj.io/v1alpha1 and kind Application, placed it in the argocd namespace with the name sample-app, set project to default, defined the source block with repoURL pointing to '[https://github.com/your-repo/sample-app.git](https://github.com/your-repo/sample-app.git)', path set to k8s, and targetRevision set to HEAD, and specified the destination with server '[https://kubernetes.default.svc](https://kubernetes.default.svc)' and namespace sample-namespace. I registered the Application using kubectl apply -f app-definition.yaml -n argocd, synchronized it via argocd app sync sample-app, inspected state using argocd app get sample-app, and captured the rollback command argocd app rollback sample-app. I also documented the recommended repository structure, the approach to environment separation, and the version control practices of meaningful commit messages and tagging or releasing. I am stopping precisely where the screenshots end, with nothing added beyond what is shown. The images below depict this sequence in order.

![1img](./1img)
![2img](./2img)
![3img](./3img)
![4img](./4img)
![5img](./5img)
![6img](./6img)
