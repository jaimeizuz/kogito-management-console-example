## Start Kogito app in Dev Mode
If you want to run the Kogito app in dev mode (no docker compose, no management console):
1. In the ```kogito-bpmn-app``` folder, execute the following command: ```mvn clean quarkus:dev```

## Start compose with Management Console
If you want to run the Kogito app and the Management Console with OIDC integration:
1. In the ```kogito-bpmn-app``` folder, execute the following command: ```mvn "-Pcontainer" clean package```
2. In the root folder, execute the following command: ```docker compose -p kogito-management-console up -d```

## Start a process instance
A Postman Collection is provided in the root folder. Follow these steps to create a process instance, get the first user task and complete it:

1. Execute the "Get Token" request in the "OIDC requests" folder.
2. Execute the "Start Hiring Process Instance" request in the "Kogito Runtime" folder.
3. Execute the "Get user tasks (GENERIC)" request in the "Kogito Runtime" folder.
4. Execute the "Complete (GENERIC)" request in the "Kogito Runtime" folder.

All the steps can be tracked by adding the runtime to the Management Console:
1. Access the Kogito Management Console: ```http://localhost:8280```
2. Add the Kogito runtime: ```http://localhost:8081```
3. Log into the Kogito runtime with user&password ```jdoe:jdoe```