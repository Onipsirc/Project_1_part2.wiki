Welcome to the Project_1_part2 wiki!

Special Issue 1: How to freeze instance
To preserve data, you can create an AMI from your EC2 instance.
In the instance summary of your EC2, go to actions->images and templates->create image
You can then create a snapshot and export that to S3.
Finally, you can import the AMI back as an image when needed.
There are costs associated for keeping EBS snapshots and storing in S3.

Special Issue 2: Instance IP address
To publish the URL to the public, an elastic IP address may be used. AWS will provide one elastic IP for free.

Link to Website: [54.204.118.0](http://54.204.118.0)

https://youtu.be/lAGHCEffjzw

![image](https://github.com/user-attachments/assets/1b16b75c-ff36-4578-8291-295d1fdfb98d)
1. Run docker build in the root folder of your project. You will need a dockerfile.

![image](https://github.com/user-attachments/assets/56cfb16c-e9f4-4531-8223-10f24e7dd58a)
2. In Docker Desktop, click the created image and push to docker hub.

![image](https://github.com/user-attachments/assets/9fa743d9-0030-41b1-8a81-eb1175d152be)

3. In puTTy or another shell, access your EC2 instance, do docker pull and docker run to launch the container.

![image](https://github.com/user-attachments/assets/cdf5d636-1163-48a0-990e-1f6720a7c9a0)


