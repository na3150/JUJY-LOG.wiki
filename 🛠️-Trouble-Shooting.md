프로젝트를 진행하면서 해결했던 trouble shooting 과정을 기록하는 공간입니다.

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
