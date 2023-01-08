Status: Open

# Pull Request
None

# Issues
https://github.com/minio/operator/issues/1337

# Steps: Add console endpoint

1a. Follow steps in https://github.com/allanrogerr/operator/wiki/%5Bbug%5D-ensure-non-empty-$HOME-in-deployments-%231337 to reproduce issue

b. Clone 
git clone https://github.com/allanrogerr/console.git

c. Download swagger using instruction for Static library on:
https://github.com/go-swagger/go-swagger/blob/master/docs/install.md 

d. Install any missing dependencies e.g.
sudo apt-get install jq

e. Make swagger
cd console
make swagger-gen

f. Create image an push to docker repo
docker tag docker.io/minio/console:add-tenant-runtimeclass-dev allanrogerreid/console:add-tenant-runtimeclass-dev
docker push allanrogerreid/console:add-tenant-runtimeclass-dev

g. Clone operator
git clone https://github.com/allanrogerr/operator.git

h. In operator resources/base/console-ui.yaml, add reference to new image

i. In testing/deploy-tenant.sh edit out references to "kind"

