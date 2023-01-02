### Here are the steps to run a dockerized application on AWS:

1. Create an EC2 Linux instance on AWS: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html
2. Connect the EC2 instance using one of the methods described here: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstances.html
3. Install docker on the Linux EC2 instance: https://docs.docker.com/engine/install/ubuntu/
4. Transfer the project folder to the EC2 instance: https://asf.alaska.edu/how-to/data-recipes/moving-files-into-and-out-of-an-aws-ec2-instance-windows/
5. Run _docker-compose up_ command in EC2 under the project folder.
6. Set inbound and outbound security rules, so that the application can be reached over the internet: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/authorizing-access-to-an-instance.html


