Welcome to the Satish-10 wiki!

# Day 2
**Docker** --> Docker is an operating system for containers

mkdir myapp --> Make the directory of myapp
cd myapp
touch Dockerfile --> To create dockerfile

FROM alpine
RUN apk add --no-cache curl
CMD ["echo", "Hello from Docker!"]

cat Dockerfile

docker build -t my-alpine-app. -->Convert to image
docker run my-alpine-app

rm filename -->to remove the file

mkdir myapp && cd myapp
touch dockerfile --> To create a app.py file

FROM python:3
WORKDIR /app
COPY . /app
RUN pip install flask
CMD ["python", "app.py"]

touch app.py
past in file to created app.py
from flask import Flask
app = Flask(__name__)

@app.route("/")
def index():
    return "Hello, Web from Docker!"

if __name__ == "__main__":
    app.run(host="0.0.0.0")

docker build -t flask-app . -->build the application (convert to image)
docker run -p 5000:5000 flask-app --> run in port 5000

**# Day 3**

SSH commands on cmd

ssh --> to check the ssh present in computer
ssh-key1 --> Name of the ssh file
leave the Password
ssh -i sshkey1 ip172-18-0-26-d1ibu8a91nsg009ivgq0@direct.labs.play-with-docker.com --> to take the docker in command front
 
_**Git and GitHub**_

git --> version control system is a tool that helps to track changes in code.
    --> Git is a version control system.

GitHub --> website that allows develops to store and mange their code using git.

inurl --> click
insite

