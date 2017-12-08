1.create k8 from bluemix
2.bx login -a https://api.ng.bluemix.net
3.bx cs cluster-config mycluster
4.
export KUBECONFIG=/root/.bluemix/plugins/container-service/clusters/mycluster/kube-config-hou02-                                                                   mycluster.yml
5.cat ss-rc.yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: ss
spec:
  replicas: 1
  selector:
    app: ss
  template:
    metadata:
      name: ss
      labels:
        app: ss
    spec:
      containers:
      - name: ss
        image: blackwhites/shadowsock
        ports:
        - containerPort: 443
          name: tcp
        - containerPort: 3306
          protocol: UDP
          name: udp
6
apiVersion: v1
kind: Service
metadata:
  name: ss-rc-svc
spec:
  selector:
    app: ss
  type: NodePort
  ports:
  - protocol: TCP
    name: tcp
    port: 443
    nodePort: 30443
  - protocol: UDP
    name: udp
    port: 3306
    nodePort: 30900
7.creat shadowsocks client 


