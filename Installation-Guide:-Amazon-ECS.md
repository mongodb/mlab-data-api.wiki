## Contents

This page contains instructions for deploying the mLab Data API to [Amazon Elastic Container Service (ECS)](https://aws.amazon.com/ecs/) and maintaining the configuration of the deployment after it is running.

* [Prerequisites](#prerequisites)
* [Deploying to Amazon ECS](#deploying-to-amazon-ecs)
  * [1. Login to ECS and click "Get Started"](#1-login-to-ecs-and-click-get-started)
  * [2. Configure custom container](#2-configure-custom-container)
  * [3. Configure task](#3-configure-task)
  * [4. Configure service](#4-configure-service)
  * [5. Configure cluster](#5-configure-cluster)
  * [6. Build](#6-build)
  * [7. Find your service's DNS name](#7-find-your-services-dns-name)
  * [8. Enable SSL](#8-enable-ssl)
* [Modifying Running Configuration](#modifying-running-configuration)

## Prerequisites

### 1. Sign up for AWS

* If you do not already have an AWS account, you can sign up for one here: https://portal.aws.amazon.com/billing/signup

### 2. Create an IAM user

* You will need an AWS Identity and Access Management (IAM) user with the `AdministratorAccess` policy.  If you do not already have such a user, you can follow the instructions to create one here:  https://docs.aws.amazon.com/AmazonECS/latest/developerguide/get-set-up-for-amazon-ecs.html#create-an-iam-user

## Deploying to Amazon ECS

### 1. Login to ECS and click "Get Started"

* Login to the [Amazon ECS console](https://console.aws.amazon.com/ecs/home?region=us-east-1#/getStarted)
* Make sure your ECS console is in the same region as your MongoDB deployment(s)
* Click the blue "Get Started" button ([Fig. 1](#figure_1))
  * If you end up on the "Clusters" page, click the grey "Get Started" button (NOT the blue "Create Cluster" button)

<a name="figure_1">

> _Figure 1:_  ([go back ⬆️](#1-login-to-ecs-and-click-get-started))
>
> <img title="Get Started" src="https://github.com/mongodb/mlab-data-api/wiki/images/01_get_started.png" width="600">


### 2. Configure custom container

* Click the "Configure" button in the "custom" container definition ([Fig. 2](#figure_2))
* Fill out the following container fields ([Fig. 3](#figure_3)):
  * **Container name**: mlab-data-api
  * **Image**: quay.io/mongodb/mlab-data-api
  * **Port mappings**: 8080 | tcp
* Expand the “Advanced” settings and fill out the environment variables ([Fig. 4](#figure_4)):
  * **`MLAB_DATA_API_KEY`**: Secret API key for authenticating all requests
  * **`MLAB_DATA_API_CONFIG`**: Raw JSON config (see [Configuration](https://github.com/mongodb/mlab-data-api/wiki/Configuration) for more info)
    * Configure the port as 8080
* Click the blue "Update" button

<a name="figure_2">

> _Figure 2:_  ([go back ⬆️](#2-configure-custom-cluster))
>
> <img title="Container" src="https://github.com/mongodb/mlab-data-api/wiki/images/02_container.png" width="600">

<a name="figure_3">

> _Figure 3:_  ([go back ⬆️](#2-configure-custom-cluster))
>
> <img title="Custom container" src="https://github.com/mongodb/mlab-data-api/wiki/images/02_custom_container.png" width="600">

<a name="figure_4">

> _Figure 4:_  ([go back ⬆️](#2-configure-custom-cluster))
>
> <img title="Environment vars" src="https://github.com/mongodb/mlab-data-api/wiki/images/02_env_vars.png" width="700">


### 3. Configure task

* Click the "Edit" button in the "Task Definition" section
* Set the "Task definition name" to "mlab-data-api" ([Fig. 5](#figure_5))
* Click the blue "Save" button
* Click the blue "Next" button

<a name="figure_5">

> _Figure 5:_  ([go back ⬆️](#3-configure-task))
>
> <img title="Task" src="https://github.com/mongodb/mlab-data-api/wiki/images/03_task.png" width="600">

### 4. Configure service

* For "Load balancer type" choose "Application Load Balancer" ([Fig. 6](#figure_6))
* Click the blue "Next" button

<a name="figure_6">

> _Figure 6:_  ([go back ⬆️](#4-configure-service))
>
> <img title="Service" src="https://github.com/mongodb/mlab-data-api/wiki/images/04_service.png" width="600">

### 5. Configure cluster

* Set "Cluster name" to "mlab-data-api" ([Fig. 7](#figure_7))
* Click the blue "Next" button 

<a name="figure_7">

> _Figure 7:_  ([go back ⬆️](#5-configure-cluster))
>
> <img title="Cluster" src="https://github.com/mongodb/mlab-data-api/wiki/images/05_cluster.png" width="600">

### 6. Build

* If everything looks good, click the blue "Create" button
* Wait for service to finish provisioning
* Click "View service"

### 7. Find your service's DNS name

* To make requests to the API, you’ll need the DNS address for the gateway.  To find it, first click on the “Target Group Name” under “Load Balancing” in the “Details” tab of the service, which will take you to the group. ([Fig. 8](#figure_8))
* Click on the "Load balancer" ID in the "Basic Configuration" section to go to the load balancer configuration. ([Fig. 9](#figure_9))
* Copy the "DNS name" from the "Basic Configuration" section and use that as the base URL for your API requests. ([Fig. 10](#figure_10))
  * Consider creating a more useful DNS entry that maps to the above DNS name for convenience.

<a name="figure_8">

> _Figure 8:_  ([go back ⬆️](#7-find-your-services-dns-name))
>
> <img title="Service" src="https://github.com/mongodb/mlab-data-api/wiki/images/07_service.png" width="600">

<a name="figure_9">

> _Figure 9:_  ([go back ⬆️](#7-find-your-services-dns-name))
>
> <img title="Group" src="https://github.com/mongodb/mlab-data-api/wiki/images/07_group.png" width="600">

<a name="figure_10">

> _Figure 10:_  ([go back ⬆️](#7-find-your-services-dns-name))
>
> <img title="Load Balancer" src="https://github.com/mongodb/mlab-data-api/wiki/images/07_load_balancer.png" width="600">

### 8. Enable SSL

The default load balancer that the above process creates for you is using plain HTTP on port 8080.  If you want to enable SSL (HTTPS) for a more secure connection, follow these instructions:

* Navigate to your load balancer as described in the previous step
* On the "Listeners" tab, click the "Add listener" button ([Fig. 11](#figure_11))
* Fill out the form: ([Fig. 12](#figure_12))
  * In the **Protocol : port** section, set the Protocol to "HTTPS" and the port to "443"
  * In the "Default action(s)" section, click "Add action" 
    * Choose "Forward to..."
    * In the “Target group:” field, select the target group for the mlab-data-api service
    * Click on the blue check icon to save.
  * Choose your security policy
    * If you are unsure which policy to use, [Amazon recommends using ELBSecurityPolicy-2016-08](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/elb-security-policy-table.html)
  * Choose your SSL certificate, optionally creating a new one if needed
  * Click the "Save" button
* Click the yellow triangle next to the newly created listener ([Fig. 13](#figure_13))
* Click the link to the security group in the tooltip that appears
* Click on the security group ([Fig. 14](#figure_14))
* Edit the inbound rules and change the type to HTTPS and allow traffic from "Anywhere" (or something more restrictive if desired) ([Fig. 15](#figure_15))
* Click "Save rules"
* Remove the existing HTTP:8080 listener from the load balancer

<a name="figure_11">

> _Figure 11:_  ([go back ⬆️](#8-enable-ssl))
>
> <img title="Load Balancer" src="https://github.com/mongodb/mlab-data-api/wiki/images/08_add_listener.png" width="600">

<a name="figure_12">

> _Figure 12:_  ([go back ⬆️](#8-enable-ssl))
>
> <img title="Load Balancer" src="https://github.com/mongodb/mlab-data-api/wiki/images/08_listener.png" width="600">

<a name="figure_13">

> _Figure 13:_  ([go back ⬆️](#8-enable-ssl))
>
> <img title="Load Balancer" src="https://github.com/mongodb/mlab-data-api/wiki/images/08_warning.png" width="800">

<a name="figure_14">

> _Figure 14:_  ([go back ⬆️](#8-enable-ssl))
>
> <img title="Load Balancer" src="https://github.com/mongodb/mlab-data-api/wiki/images/08_security_groups.png" width="600">

<a name="figure_15">

> _Figure 15:_  ([go back ⬆️](#8-enable-ssl))
>
> <img title="Load Balancer" src="https://github.com/mongodb/mlab-data-api/wiki/images/08_rule.png" width="600">

## Modifying Running Configuration

Follow these steps to change the API key (`MLAB_DATA_API_KEY`) or configuration (`MLAB_DATA_API_CONFIG`) of your running mLab Data API ECS deployment

### 1. Create new task revision
* Click on "Task Definitions" in the left nav
* Select the checkbox next to the "mlab-data-api" task ([Fig. 16](#figure_16))
* Click "Create new revision"

<a name="figure_16">

> _Figure 16:_  ([go back ⬆️](#1-create-new-task-revision))
>
> <img title="Task Definitions" src="https://github.com/mongodb/mlab-data-api/wiki/images/m_01_task_definitions.png" width="600">

### 2. Modify container configuration
* Scroll down to "Container Definitions" section
* Click on the "mlab-data-api" container ([Fig. 17](#figure_17))
* Scroll down to the "Environment variables" section
* Modify the `MLAB_DATA_API_KEY` and `MLAB_DATA_API_CONFIG` variables as needed ([Fig. 18](#figure_18))
* Click the blue "Update" button
* Click the blue "Create" button

<a name="figure_17">

> _Figure 17:_  ([go back ⬆️](#2-modify-container-configuration))
>
> <img title="Container Definitions" src="https://github.com/mongodb/mlab-data-api/wiki/images/m_02_container_definitions.png" width="600">

<a name="figure_18">

> _Figure 18:_  ([go back ⬆️](#2-modify-container-configuration))
>
> <img title="Environment Variables" src="https://github.com/mongodb/mlab-data-api/wiki/images/m_02_environment_variables.png" width="800">

### 3. Deploy new task revision
* Click on "Clusters" in the left nav
* Click on the "mlab-data-api" cluster ([Fig. 19](#figure_19))
* In the "Services" tab, click on the "mlab-data-api-service" ([Fig. 20](#figure_20))
* Click the blue "Update" button ([Fig. 21](#figure_21))
* In the "Task Definition" section, select the latest revision ([Fig. 22](#figure_22))
* Click "Skip to review"
* Click "Update service"

<a name="figure_19">

> _Figure 19:_  ([go back ⬆️](#3-deploy-new-task-revision))
>
> <img title="Clusters" src="https://github.com/mongodb/mlab-data-api/wiki/images/m_03_clusters.png" width="600">

<a name="figure_20">

> _Figure 20:_  ([go back ⬆️](#3-deploy-new-task-revision))
>
> <img title="Cluster" src="https://github.com/mongodb/mlab-data-api/wiki/images/m_03_cluster.png" width="600">

<a name="figure_21">

> _Figure 21:_  ([go back ⬆️](#3-deploy-new-task-revision))
>
> <img title="Service" src="https://github.com/mongodb/mlab-data-api/wiki/images/m_03_service.png" width="800">

<a name="figure_22">

> _Figure 22:_  ([go back ⬆️](#3-deploy-new-task-revision))
>
> <img title="Revision" src="https://github.com/mongodb/mlab-data-api/wiki/images/m_03_revision.png" width="600">

