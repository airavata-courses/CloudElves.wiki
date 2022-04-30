ssh -i elves_key exouser@149.165.157.38


-- install helm

curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh

helm repo add bitnami https://charts.bitnami.com/bitnami

-- create directories

sudo mkdir /bitnami 
sudo mkdir /bitnami/mysql 
sudo mkdir /bitnami/postgresql 
sudo mkdir /hashicorp 
sudo mkdir /hashicorp/consul

-- clone repo

git clone https://github.com/apache/airavata-custos.git
git checkout develop


-- deploying cert-manager

k apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.8.0/cert-manager.yaml

kubectl apply -f letsencrypt-prod-cluster-issuer.yaml

-- deploying keycloak

k create namespace keycloak

--- deploy postgres


cd /airavata-custos/custos-utilities/deployment-scripts/keycloak/postgresql

k apply -f pv.yaml
k apply -f pv1.yaml
k apply -f pv2.yaml

helm install keycloak-db-postgresql bitnami/postgresql -f postgresql-values.yaml -n keycloak --version 10.12.3

To get the password for "postgres" run:

    export POSTGRES_ADMIN_PASSWORD=$(kubectl get secret --namespace keycloak keycloak-db-postgresql -o jsonpath="{.data.postgresql-postgres-password}" | base64 --decode)

To get the password for "CHANGE_ME" run:

    export POSTGRES_PASSWORD=$(kubectl get secret --namespace keycloak keycloak-db-postgresql -o jsonpath="{.data.postgresql-password}" | base64 --decode)


-- install olm

k create -f https://raw.githubusercontent.com/operator-framework/operator-lifecycle-manager/master/deploy/upstream/quickstart/crds.yaml

k create -f https://raw.githubusercontent.com/operator-framework/operator-lifecycle-manager/master/deploy/upstream/quickstart/olm.yaml


-- install keycloak operator

git clone https://github.com/keycloak/keycloak-operator.git

a) in postgres-values.yml, modify all username and password to "postgres". since "postgres" is a superuser and keycloak requires superuser access to postgres.
b) volume size to same as persistant volume size (in pv.yaml)
c) update the username and password in keycloak-db-secret.yaml to same as postgres-values.yml (postgres)


cp airavata-custos/custos-utilities/deployment-scripts/keycloak/operator.yml keycloak-operator/deploy/operator.yaml 

cd keycloak-operator

make cluster/prepare

kubectl apply -f deploy/operator.yaml -n keycloak

-- install keycloak

kubectl apply -f keycloak-db-secret.yaml -n keycloak

kubectl apply -f custos-keycloak.yaml -n keycloak

-- install ingress

kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v0.44.0/deploy/static/provider/baremetal/deploy.yaml

--- install ingress for keycloak

update ingress.yaml file in keycloak directory: update hostname in to master's hostname (js-157-36.jetstream-cloud.org)

k apply -f ingress.yaml -n keycloak

above apply will create a tls-certificate in keycloak namespace, check by running

k get certificate -n keycloak

--- verification

access keycloak on https://hostname/auth

