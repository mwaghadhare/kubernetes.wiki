In this post we will cover basics & working of Helm Charts.

Before starting with 
## what is Helm ?.
 Will go back in the time when we were not having Package Manager like(apt & yum ) to install apache,nginx etc.During those days people use to download binaries compile and install. So for example to install apache every organization had their own methods ,steps to install packages.So there was no standard method to install packages .

Well then Package Managers like (YUM & APT) were introduced & which had a standard method ,steps to install packages. That’s how it made the life easy.

So in todays world most of the companies are running their container workload on Kubernetes . 

In Kubernetes world to run a simple apache container every organization have their own manifests(YAML) files.There is no standard method defined to deploy containers into Kube cluster.

Now HELM comes with the solution for all the above problems.

What is HELM ???. In simple language Helm is a package Manager for Kubernetes. Package managers (like yum and APT) are a big reason many of the popular Linux distributions are as successful as they are. They provide a standard, opinionated way to install, configure, upgrade, and run an application in a matter of minutes. And the packages themselves are open source, and anyone can contribute to them.
This is exactly what Helm does for Kubernetes.

Helm is made of two components: A server called Tiller, which runs inside your Kubernetes cluster and a client called helm that runs on your local machine. A package is called a chart to keep with the maritime theme.

With the Helm client, you can browse package repositories (containing published Charts) and deploy those Charts on your Kubernetes cluster. Helm will pull the Chart and talking to Tiller will create a release (an instance of a Chart).

## Structure of a Chart:
A Chart is easy to demystify; it is an archive of a set of Kubernetes resource manifests that make up a distributed application. Check the GitHub repository, where the Kubernetes community is curating Charts. As an example, let’s have a closer look at the MariaDB chart. The structure is as follows:
`├── Chart.yaml
├── README.md
├── templates
│   ├── NOTES.txt
│   ├── _helpers.tpl
│   ├── configmap.yaml
│   ├── deployment.yaml
│   ├── pvc.yaml
│   ├── secrets.yaml
│   └── svc.yaml
└── values.yaml`

1. Chart.yaml = contains some metadata about the Chart, such as its name, version, keywords.
2. values.yaml=contains keys and values that are used to generate the release in your Cluster. These values are replaced in the resource manifests .

3. configMap.yaml=contains database configuration.

4. secrets.yaml= database passwords are stored in secret file.

The actual values of the passwords are read from the values.yaml file. 
you To run Jenkins container in kube cluster you just need two commands .

1. you need to search the stable package using below command

`helm search jenkins`

2. select the appropriate package and install it

`helm install <package name>`

It will deploy a jenkins container in your Kube cluster.
Hope this helps you in understanding basics of helm chart

## Getting started with helm

1) How to install helm:
Download the binary of helm :
https://kubernetes-helm.storage.googleapis.com/helm-v2.4.1-linux-amd64.tar.gz
Github Url: https://github.com/kubernetes/helm
Extract the tar file and move helm binary to /usr/local/bin/

2) Getting started with Helm:
Type $ helm init command to initialize the helm charts/repository on your local machine.

Helm is made of two components: A server called Tiller, which runs inside your Kubernetes cluster and a client called helm that runs on your local machine. A package is called a chart to keep with the maritime theme.
It will deploy a tiller pod in your Kube cluster as Deployment object.
You can try basic commands to check wheather everything is working fine .
e.g helm search jenkins

`root@pmw-softwares:/home/mukeshw/# $ helm search jenkins`

NAME VERSION DESCRIPTION
stable/jenkins 0.6.2 Open source continuous integration server. It s…
To install jenkins in Kubernetes using helm

`$ helm install stable/jenkins`

As you can see it will create all the neccessary objects such as Deployment ,Service ,ConfigMap,Secrets etc.
Thats how easy it is with helm charts !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

3) Creating your custom charts using helm :
First you need to create your project
$ helm create sample-php-app
Directory structure that will be created inside your sample-php-app is as below:.
| — charts
| — Chart.yaml
| — templates
| | — deployment.yaml
| | — _helpers.tpl
| | — ingress.yaml
| | — NOTES.txt
| ` — service.yaml
` — values.yaml

Chart.yaml contains metadata about the chart. You can use the defaults.
charts/ holds any dependency charts. You can delete this folder now. This is used when building a chart from component charts.

templates/ holds all of your template files! This is where you do your work.
values.yaml holds any variables you want to reference in your templates. These are the configuration options you present to the end user.

Note : Pass all the necessary varaible into values.yaml file .

My reference values.yaml file in GitHub:
Note : I have changed type to NodePort from ClusterIP as i want to access the application from internet.

4) So before deploying application in Kube cluster you can have dry run in debug mode to check wheather everything is working fine.

`$ helm install — dry-run — debug — name sample-php-app — namespace default sample-php-app/`

5) Now you can deploy the application in your Kube clsuter using Helm

`$ helm install — name sample-php-app — namespace default sample-php-app`

It has created a deployment object as well as Service with Type as NodePort in Kube Cluster
Now you can access the application using PUBLIC IP of your worker node & NodePort

6) How to Upgrade and Deploy application using helm.
Update the image tag in values.yaml and Chart version in Charts.yaml
Now you are all set to upgarde your application version using helm

`$ helm upgrade sample-php-app sample-php-app/`

Bingoooo !!!!! Maggiccc it has done rolling update in background with Zero-downtime

7) Rollback Application to old version using helm

`$ helm history sample-php-app`

Above command will give you the revision history
So currently i am running version 3 in cluster now i want to roll back to previuos version 2.

`$ helm rollback sample-php-app 2`

It will rollback your application to prevsious version with image having tag as 1 and version 2 .

7) To check all the deploymets done using helm :

`$ helm list`

8) Delete application using helm:

`$ helm delete sample-php-app`

Great!!!!!!! It has deleted all the objects it has created in Kubernetes cluster.