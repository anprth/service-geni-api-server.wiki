Welcome to the service-geni-api-server wiki!

Backend Service Deployment on AWS EC2 instance:

Pre-requiste:
	•	JDK 1.8+
	•	Maven 3.1+

https://github.com/sethiraj/service-geni-api-server
Ubuntu 18.04
Tutorial to create EC2 instance with linux - https://sumantmishra.medium.com/securely-ssh-into-aws-ec2-linux-instance-42ad8a322ac5

Generate war file - mvn clean install 

java -jar service-genie-api-0.0.1-SNAPSHOT.war &

Setting static ip - https://aws.amazon.com/premiumsupport/knowledge-center/ec2-associate-static-public-ip/

Frontend:

root password - newrootadmin

https://github.com/sudeesh/service-genie

Tutorial to setup node project in AWS - https://sumantmishra.medium.com/how-to-deploy-node-js-app-on-aws-with-github-db99758294f1
