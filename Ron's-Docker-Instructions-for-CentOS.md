Hi.

sudo yum update

tee /etc/yum.repos.d/docker.repo <<-'EOF'
[dockerrepo]
name=Docker Repository
baseurl=https://yum.dockerproject.org/repo/main/centos/7/
enabled=1
gpgcheck=1
gpgkey=https://yum.dockerproject.org/gpg
EOF

yum install docker-engine
systemctl enable docker.service
systemctl start docker

yum install epel-release
yum install -y python-pip

Then you can install Docker Compose:

pip install docker-compose


yum upgrade python*
pip install backports.ssl_match_hostname --upgrade
