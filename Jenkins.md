* Jenkins is running on our VM on http://se2-d.compute.dtu.dk:8080/
* Login credentials are posted on the discord server.
* Jenkins deploys the backend by using `docker compose`.
  * http://se2-d.compute.dtu.dk:5000/swagger/index.html
  * http://se2-d.compute.dtu.dk:5001/swagger/index.html
* A webhook is added such that when branch `main` changes the deploy script will run on Jenkins.
