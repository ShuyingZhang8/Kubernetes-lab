# Kubernetes Lab

## Steps and Screenshots

Apply the deployment manifest

`kubectl apply -f echo-web-deploy-v1.yaml`

Output:
![alt text](screenshots/apply.png)

Observe creation of Deployment, ReplicaSet, and Pods

`kubectl get deploy,rs,pods -l app=echo`

Output:
![alt text](screenshots/get.png)

Wait/Check for successful rollout

`kubectl rollout status deployment/echo-web`

Output:
![alt text](screenshots/rollout.png)

Deep dive into the object spec and events

`kubectl describe deployment echo-web`

Output:
![alt text](screenshots/describe.png)

Increase replica count to 5

`kubectl scale deployment/echo-web --replicas=5`

Output:
![alt text](<screenshots/scale 5.png>)

Watch new pods initialize

`kubectl get pods -l app=echo -w`

Output:
![alt text](<screenshots/get pods.png>)



