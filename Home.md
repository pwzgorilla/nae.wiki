### What is nae?
Nae is a app engine use docker as its backend. With it you can run your app in few seconds.

It is used for automatic pull specified code branch from repos and run it. It also can deploy your apps in a convenient way.

nae is designed contain three components, nae-api, nae-image and nae-container.

### How to install?
* git clone https://github.com/pwzgorilla/nae.git
* cd nae 
* pip install -r requests.txt
* python setup.py install

### How to run?
* nae-api
* nae-image
* nae-container

### Api

#### Project
* list projects  
  GET  /v1/projects
* show project   
  GET  /v1/projects/id
* create project   
  POST /v1/projects
* delete project   
  DELETE /v1/projects/id
* update project   
  PUT /v1/projects/id

