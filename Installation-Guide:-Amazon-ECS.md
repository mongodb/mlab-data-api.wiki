## Prerequisites

* [Setting up with Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/get-set-up-for-amazon-ecs.html)

## Deploying to Amazon ECS

**WIP**

### 1. Login to ECS and click "Get Started"

* Login to the [Amazon ECS console](https://console.aws.amazon.com/ecs/home?region=us-east-1#/getStarted)
* Switch to the us-east-1 region if necessary
* Click the blue "Get Started" button
  * If you end up on the "Clusters" page, click the grey "Get Started" button (NOT the blue "Create Cluster" button)

![Get Started](https://github.com/mongodb/mlab-data-api/wiki/images/01_get_started.png)

### 2. Configure custom container

* Click the "Configure" button in the "custom" container definition
* Fill out the following container fields:
  * **Container name**: mlab-data-api
  * **Image**: quay.io/mongodb/mlab-data-api
  * **Port mappings**: 8080 | tcp
* Expand the “Advanced” settings and fill out the environment variables:
  * **`MLAB_DATA_API_KEY`**: Secret API key for authenticating all requests
  * **`MLAB_DATA_API_CONFIG`**: Raw JSON config (see [Configuration](https://github.com/mongodb/mlab-data-api/wiki/Configuration) for more info)
    * Configure the port as 8080
* Click the blue "Update" button

### 3. Configure task

* Click the "Edit" button in the "Task Definition" section
* Set the "Task definition name" to "mlab-data-api"
* Click the blue "Save" button
* Click the blue "Next" button

### 4. Configure service

* For "Load balancer type" choose "Application Load Balancer"
* Click the blue "Next" button

### 5. Configure cluster

* Set "Cluster name" to "mlab-data-api"
* Click the blue "Next" button

### 6. Build

* If everything looks good, click the blue "Create" button
* Wait for service to finish provisioning
* Click "View service"

### 7. Make requests to API

* To make requests to the API, you’ll need the DNS address for the gateway.  To find it, first click on the “Target Group Name” under “Load Balancing” in the “Details” tab of the service, which will take you to the group.
* Click on the "Load balancer" ID in the "Basic Configuration" section to go to the load balancer configuration.
* Copy the "DNS name" from the "Basic Configuration" section and use that as the base URL for your API requests.
  * Consider creating a more useful DNS entry that maps to the above DNS name for convenience.