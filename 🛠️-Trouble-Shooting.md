프로젝트를 진행하면서 해결했던 **Trouble Shooting 과정을 기록하는 공간**입니다.

<br>

## Fargate : AWS LoadBalancer Controller
```
🩸 LB를 생성하기 위해 Helm으로 aws load balancer controller를 설치해줬지만, LB의 엔드포인트가 지속적으로 pending 상태라는 문제가 발생
```
helm으로 설치했으나, EXTERNAL-IP에 엔드포인트가 뜨는 것이 아니라 <pending> 상태가 되어 확인해보니, **aws-load-balancer-controller가 unavailable**

```
kubectl get deployment -n kube-system aws-load-balancer-controller     

NAME                           READY   UP-TO-DATE   AVAILABLE   AGE
aws-load-balancer-controller   0/2     2            0           8m31s
```
![image](https://github.com/na3150/JUJY-LOG/assets/64996121/4624a653-a124-4eea-bcf4-766313f14753)

```
⭐️ fargate 배포에는 region과 vpcId가 필요하다.
```
[AWS Load Balancer Failed to Deploy](https://stackoverflow.com/questions/64727613/aws-load-balancer-failed-to-deploy)

다음과 같이 helm 설치 시 **region과 vpcId를 지정 후, 성공**

```
helm install aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system --set clusterName=jujy-eks-cluster --set serviceAccount.create=false --set serviceAccount.name=aws-load-balancer-controller --set region=us-east-1 --set vpcId=vpc-02e6a5ae075f2be80
```
endpoint가 정상적으로 출력되는 것을 확인!

```
kubectl get deployment aws-load-balancer-controller -n kube-system
NAME                           READY   UP-TO-DATE   AVAILABLE   AGE
aws-load-balancer-controller   2/2     2            2           8m59s
```
<br>

## CodeBuild의 buildspec.yml process 과정 중 : docker build 실패
![image](https://github.com/na3150/JUJY-LOG/assets/64996121/b8ef78d9-5886-4865-8eee-27d871b3dd33)

CloudWatch 로그 기록을 확인
```
2023-03-27T19:06:09.542+09:00

toomanyrequests: You have reached your pull rate limit. You may increase the limit by authenticating and upgrading: https://www.docker.com/increase-rate-limit

2023-03-27T19:06:09.542+09:00	

[Container] 2023/03/27 10:06:09 Command did not exit successfully docker build -t $IMAGE_REPO_NAME:$IMAGE_TAG . exit status 1
```
`docker pulling limit : toomanyrequests` 를 보아, pull rate limit 이 원인인 것으로 추정된다. 종종 같은 에러가 발생하나, 다시 빌드를 시작하면, 대개 문제 없이 다시 잘 진행된다.



<br>

## CodeBuild의 buildspec.yml process 과정 중 : AccessDenied
```
🩸 [Container] 2023/04/25 16:42:18 Running command CREDENTIALS=$(aws sts assume-role --role-arn $EKS_KUBECTL_ROLE_ARN --role-session-name codebuild-kubectl --duration-seconds 900)

An error occurred (AccessDenied) when calling the AssumeRole operation: User: arn:aws:sts::362178765990:assumed-role/tf-codebuild-jujylog-service-role/AWSCodeBuild-a9ca9c21-6f26-4541-89f1-2db4fbfc45ab is not authorized to perform: sts:AssumeRole on resource: arn:aws:iam::362178765990:role/tf-EKSCodeBuildKubectlPolicy
```
assumerole을 줄 때, role이름으로 했어야했는데, policy 이름으로 하고 있었다.
role 이름으로 수정 후 성공!

<br>
 
## CodeBuild의 buildspec.yml process 과정 중 : You must be logged in to server

```
🩸 error: You must be logged in to the server (the server has asked for the client to provide credentials)
```
terraform으로 진행해보면서 eks configmap 설정을 잊음

다음 2가지 Role을 모두 ConfigMap에 추가해줘야 한다.

1. `tf-codebuild-jujylog-service-role` 
2. `tf-EKSCodeBuildKubectlRole`

다음과 같이 configmap update 
```
eksctl create iamidentitymapping --cluster=jujy-eks-cluster --arn=arn:aws:iam::362178765990:role/tf-codebuild-jujylog-service-role --username=tf-codebuild-jujylog-service-role --group=system:masters
```
```
eksctl create iamidentitymapping --cluster=jujy-eks-cluster --arn=arn:aws:iam::362178765990:role/tf-EKSCodeBuildKubectlRole --username=build --group=system:masters
```
```
kubectl edit -n kube-system cm aws-auth
```
추가 후 빌드 성공
![image](https://github.com/na3150/JUJY-LOG/assets/64996121/2f90ecf9-3b82-43e6-b452-b8f17701cd4f)

<br>

## CodePipeline : You must be logged in to the server
```
🩸 파이프라인 실행 시 다음과 같이 에러가 발생하면서 중단됨
```
```
[Container] 2023/04/12 02:11:24 Running command kubectl apply -f kubernetes/jujy-deployment.yml

error: You must be logged in to the server (the server has asked for the client to provide credentials)
```
- [Resolve CodeBuild Unauthorized errors when connecting to Amazon EKS | AWS re:Post](https://repost.aws/knowledge-center/codebuild-eks-unauthorized-errors)
- https://github.com/kubernetes-sigs/aws-iam-authenticator/issues/268

CodeBuild 서비스 역할의 ARN을 aws-auth ConfigMap에 추가

`arn:aws:iam::362178765990:role/service-role/codebuild-cicd-jujylog-service-role` 에서 경로 `service-role` 제거

→ `arn:aws:iam::362178765990:role/codebuild-cicd-jujylog-service-role`

```
mapRoles:
	- rolearn: arn:aws:iam::362178765990:role/codebuild-cicd-jujylog-service-role
	- username: codebuild-cicd-jujylog-service-role
	- groups:
			- system: masters
```
위와 같은 형식이 되도록, 다음 명령어를 통해 rolearn을 다음과 같은 형식이 되도록 aws-auth에 추가
```
kubectl edit -n kube-system cm aws-auth
```
```
apiVersion: v1
data:
  mapRoles: "- rolearn: arn:aws:iam::362178765990:role/EksCodeBuildKubectlRole\n  username:
    build\n  groups:\n    - system:masters\n- rolearn: arn:aws:iam::362178765990:role/codebuild-cicd-jujylog-service-role\n
    \ username: codebuild-cicd-jujylog-service-role\n  groups: \n    - system:masters\n-
    groups:\n  - system:bootstrappers\n  - system:nodes\n  - system:node-proxier\n
    \ rolearn: arn:aws:iam::362178765990:role/eksctl-jujy-eks-cluster-cl-FargatePodExecutionRole-PZK6QPAJ0KZU\n
    \ username: system:node:{{SessionName}}\n"
kind: ConfigMap
metadata:
  creationTimestamp: "2023-04-12T01:36:57Z"
  name: aws-auth
  namespace: kube-system
  resourceVersion: "22885"
  uid: 46cc3a1b-015e-491d-9d42-ebe2b370f67e
```
그 후 빌드 성공!
![image](https://github.com/na3150/JUJY-LOG/assets/64996121/95eeee5f-426f-47e4-8208-185d38e76669)


<br>

## Cluster 삭제 오류
```
🩸 클러스터 삭제 과정에서 cloudformation 스택이 완전히 삭제되지 않는 문제가 발생함
```
로드밸런서의 VPC에 대한 종속성 때문! 
따라서 로드 밸런서를 삭제해준 뒤에 클러스터를 삭제해주는 것이 좋다.
```
eksctl delete cluster -f eks.yml
```