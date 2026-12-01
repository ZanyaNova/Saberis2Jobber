# Saberis2Jobber


activate virtual env:
venv\Scripts\activate


BURNICH DOCKER BUILD and PUSH (With Docker Desktop Open:

docker build -t saberis2jobber-app . 

docker tag saberis2jobber-app us-west3-docker.pkg.dev/saberis2jobber-471209/saberis2jobber/app:latest

docker push us-west3-docker.pkg.dev/saberis2jobber-471209/saberis2jobber/app:latest

THEN deploy (keeps the existing environment variables and settings):

gcloud run deploy saberis2jobber --image us-west3-docker.pkg.dev/saberis2jobber-471209/saberis2jobber/app:latest --region us-west3 --project saberis2jobber-471209

To roll back, send traffic to the previous revision:

gcloud run services update-traffic saberis2jobber --to-revisions REVISION_NAME=100 --region us-west3 --project saberis2jobber-471209

---

ZANYA DOCKER BUILD and PUSH (With Docker Desktop Open):

docker build -t saberis2jobber-app . 

docker tag saberis2jobber-app us-west1-docker.pkg.dev/gen-lang-client-0422691587/saberis2jobber-test/saberis2jobber-app

docker push us-west1-docker.pkg.dev/gen-lang-client-0422691587/saberis2jobber-test/saberis2jobber-app

THEN deploy on the website