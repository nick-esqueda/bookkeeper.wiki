# DEPLOYMENT DETAILS

EC2 Setup

- launch instance

- configure public IP to hit the instance

- make sure app is running on port 80
- ? need to set up https?

  - would need to create certs for this

  - ? how to assign cert to EC2 instance?

  - ? need to run app on port 443?

- set up automated backups from EBS to S3

EC2 Deployment:

- put the app image in AWS ECR

- install dependencies on EC2

  - docker

  - docker compose?
  - point docker to ECR

- put compose.yml on the EC2

  - you'll run "docker compose up -d" for this

  - maybe you can also do the "User Data" option in AWS console to put it there?

- ensure .env secrets are visible to the app & compose.yml

- mount the EBS volume

- make a script!

Frontend Setup:

- push to S3

- create cloudfront distribution & point to S3

- create certificates

- configure DNS settings


# PROD INFRA/OPS PLAN

schedule cronjob to run daily backups [DONE]

use FREE TRIAL of t4g.small till EOY 2024.

find solution to avoid public IPv4 address costs.

find solution to run everything on a micro or nano instance (avoid memory constraint issues)

  - can limit memory usage of mysql & sprint boot to 256MB - total 512MB. leaves room for docker.

migrate to a spot instance beginning of 2025.

figure out way to stop the instance at night, but retain an IP address (like an Elastic IP)

  - GOAL: be able to stop/start instance without manual setup to get app fully running again.


# AMAZON LINUX 2 SETUP

note: must use a micro EC2 instance type or larger. mysql startup on nano instances fail due to low memory.

note: ensure security group allows HTTP and HTTPS traffic for IPv4 and IPv6.

```
sudo amazon-linux-extras install docker -y
sudo service docker start
sudo usermod -a -G docker ec2-user
sudo chkconfig docker on
sudo curl -L https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose version
sudo reboot 
```

transfer docker compose files 

`scp -i .notes/lacey-bees-book-inventory-key-pair.pem compose-prod.yaml ec2-user@3.147.78.227:~/`

`scp -i .notes/lacey-bees-book-inventory-key-pair.pem .env.production ec2-user@3.147.78.227:~/`

install and set up nginx reverse proxy

```
ssh -i .notes/lacey-bees-book-inventory-key-pair.pem ec2-user@3.147.78.227
sudo amazon-linux-extras install nginx1 -y
sudo systemctl start nginx 
sudo systemctl enable nginx
sudo systemctl status nginx
```

add nginx configuration. see NGINX CONFIG section below for contents.

`sudo vi /etc/nginx/conf.d/api.laceybeesbookinventory.nickesqueda.com.conf`

verify nginx config file for syntax issues

`sudo nginx -t`

restart nginx to apply changes

`sudo systemctl restart nginx`

`sudo systemctl status nginx`

set up EBS volume

- make sure to attach the EBS volume to the EC2 instance in the AWS console first.

- video: https://www.youtube.com/watch?v=bpGfmUowrMM&ab_channel=KodeKloud

- list the available block devices

`lsblk`

format the volume (DONE ALREADY! - DON'T DO TWICE)

```
cd /dev
sudo file -s /dev/xvdb (will output "data" if unformatted)
sudo mkfs -t xfs xvdb
```

create a directory to mount the volume

`sudo mkdir /mnt/ebs-volume` 

mount the volume (replace /dev/xvdf with your device name)

`sudo mount /dev/xvdb /mnt/ebs-volume`

(optional) ensure volume mounts automatically after reboot by adding to /etc/fstab

`echo '/dev/xvdf /mnt/ebs-volume xfs defaults,nofail 0 2' | sudo tee -a /etc/fstab`

execute

`sudo mount -a`

verify volume was mounted successfully

`df -k`

if spinning up a new service...

create symlink to the latest backup file so compose-prod.yaml can pick it up.

`ln -s /mnt/ebs-volume/db-backups/<latest-backup>.sql backup.sql`

!!! each restart of docker-compose will overwrite the DB data with the backup!!

!!! need solution to always use latest backup file after doing a backup


start containers

`docker-compose -f compose-prod.yaml --env-file .env.production up -d`



# HOW TO BACK UP DB

copy the backup-mysql-to-s3.sh to the EC2 instance with `scp`

`scp -i .notes/lacey-bees-book-inventory-key-pair.pem scripts/backup-mysql-to-s3.sh ec2-user@18.218.75.216:~/`

make sure the file is executable

`chmod +x backup-mysql-to-s3.sh`

the backup sql file will be persisted on the EBS volume.

create symlink to the latest backup file so compose-prod.yaml can pick it up.

`ln -s /mnt/ebs-volume/db-backups/<latest-backup>.sql backup.sql`

set up a cron job to run the backup script daily

`sudo crontab -e`

`0  13 *  *  * echo -e "\n($(date)) Starting job..." >> /var/log/backup-mysql-to-s3.log && /home/ec2-user/backup-mysql-to-s3.sh >> /var/log/backup-mysql-to-s3.log 2>&1`

cron job output logs will go to /var/log/<script-name>.log

NOTE: the backup script will replace "~/backup.sql" with the just-created backup by symlinking to the backup on the EBS volume.


# NGINX CONFIG

`/etc/nginx/conf.d/api.laceybeesbookinventory.nickesqueda.com.conf`

```
server {
    listen 80;
    server_name api.laceybeesbookinventory.nickesqueda.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

# EBS VOLUME NOTES

NOTE: the device name may be different on the machine vs. in the AWS console, because the kernel may rename it.

NOTE! you must unmount the EBS volume before detaching it from the instance.
sudo umount /mnt/ebs-volume


# CERTBOT NOTES

NOTE! don't need to do any certbot stuff now - app will not use HTTPS to work around lacey's browser cert issue.

INTRUCTIONS TO GENERATE & INSTALL CERT

set up TLS cert 

(NOTE: if you save the /certbot stuff on the EBS volume, don't have to get new cert each time EC2 is terminated)

NOTE: make sure you create an A record in your DNS settings for EC2's IP before running certbot!

```
sudo amazon-linux-extras install epel -y
sudo yum install -y certbot python-certbot-nginx
sudo systemctl stop nginx
sudo certbot --nginx -d api.laceybeesbookinventory.nickesqueda.com
```

double check the config modified by certbot

`sudo vi /etc/nginx/conf.d/api.laceybeesbookinventory.nickesqueda.com.conf`

`sudo systemctl start nginx`

  - this usually fails - have to `sudo reboot` and SSH back in.

test automatic renewal

`sudo certbot renew --dry-run`

you can symlink the generated certbot directory to the EBS volume so the cert persists beyond EC2 termination.
otherwise, you can just run all certbot commands again to generate a brand new cert.

output after successful certbot run:

IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/api.laceybeesbookinventory.nickesqueda.com/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/api.laceybeesbookinventory.nickesqueda.com/privkey.pem
   Your certificate will expire on 2024-09-07. To obtain a new or
   tweaked version of this certificate in the future, simply run
   certbot again with the "certonly" option. To non-interactively
   renew *all* of your certificates, run "certbot renew"


# t4g INSTANCE NOTES:

!!! FREE TRIAL for t4g.small! it ends at end of 2024!!

to use a t4g instance (ARM architecture, graviton) you must build the image to support both x86 and ARM architectures.

Use Buildx for Multi-Architecture Build:

Install buildx if it's not already installed: (you installed on this thinkpad already)

`docker buildx install`

Create a new builder instance: (need to do this each time?)

`docker buildx create --use`

Check if builder is being used...

(also you will have a docker container named "builx_buildkit..." created)

`docker buildx inspect --bootstrap`

make sure you log in before pushing to ECR

`aws ecr-public get-login-password --region us-east-1 | docker login --username AWS --password-stdin public.ecr.aws/f0d1e9f6`

use below if you need to use a profile

`aws ecr-public get-login-password --region us-east-1 --profile <your_profile_name> | docker login --username AWS --password-stdin public.ecr.aws/f0d1e9f6`

Build the multi-architecture image and push it to your ECR repository:

`docker buildx build --platform linux/amd64,linux/arm64 -t public.ecr.aws/f0d1e9f6/lacey-bees-book-inventory-image-repo:latest --push .`

also make sure that compose-prod.yaml pulls the mysql image compatible with ARM architecture:

```
...
  db:
    image: arm64v8/mysql:latest
```



# MISC:

cURL to create a book:

```
curl -X POST \
-H 'Content-Type: application/json' \
-d '{"title": "test2", "author":"nick", "edition":null, "notes":"hi beep you can delete this", "readStatus":"READ", "bookCategoryId": 1}' \
http://52.15.52.78/api/v1/books
```
