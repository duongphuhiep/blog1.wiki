## Enable the EFK addons

```bash
minikube addons enable efk
minikube addons list
```

The EFK stack is installed on the `kube-system` namespace 

![Untitled](https://user-images.githubusercontent.com/1638594/168428334-932c777c-8e55-484b-a2ee-7e0f9108ff69.png)

## Visit kibana for the first time

```bash
minikube service list
```

![Untitled 1](https://user-images.githubusercontent.com/1638594/168428343-c6de4162-caa0-4a1f-b6ed-d53102608ef4.png)


Open kibana on your browser...

As you can see, fluentd collects logs from many different sources, but it is not really what I want. My goal is to send logs to fluentd directly from my application. fluentd can accept log from HTTP, TCP, UDP, UNIX protocol... Most application or tooling support sending logs to http, so we will.. 

## Configure fluentd to accept logs input via HTTP

- First we will find where is the fluentd configuration? check the fluentd pod you will see

```yaml
containers:
  volumeMounts:
    - name: config-volume
      mountPath: /etc/fluent/config.d
          
volumes:
  - name: config-volume
    configMap:
      name: fluentd-es-config
```

⇒ so the config of fluentd is in the ConfigMap `fluentd-es-config`

- shell-connect to the fluentd pod to find out the fluentd version, so that you can go the to the [right fluentd documentation](https://docs.fluentd.org/v/0.12/input/http), and (sort of) understand the current value of the `fluentd-es-config`
- [following the documentation](https://docs.fluentd.org/v/0.12/input/http) we will add to the `system.input.conf` the following config

```yaml
<source>
  @type http
  port 8424
  bind 0.0.0.0
  body_size_limit 32m
  keepalive_timeout 10s
</source>
```

so we will apply the following config map:

[fluentd-configmap.yaml](https://gist.github.com/duongphuhiep/9635d227c69868476427dbae7e6c6559#file-fluentd-configmap-yaml)



```bash
kubectl apply -f fluentd-configmap.yaml
```

Now our fluentd application can collect logs data via http, port 8424

Unfortunately it can only collect logs data inside the pod (so it is quite useless)

## Expose the fluentd service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: fluentd-logging
  namespace: kube-system
  labels:
    addonmanager.kubernetes.io/mode: Reconcile
    k8s-app: fluentd-logging
    kubernetes.io/minikube-addons: efk
spec:
  ports:
    - protocol: TCP
      port: 8424
      targetPort: 8424
      nodePort: 32424
  selector:
    k8s-app: fluentd-es
  type: NodePort
```

I created the `fluentd-logging` service so that my application can send log to fluentd

- from inside the K8s cluster, via `fluentd-logging:8424`
- or from outside the K8s cluster, via

![Untitled 2](https://user-images.githubusercontent.com/1638594/168428480-4e2fadec-2e26-4f72-a37e-7bbdfcb0704d.png)

## Test

now we will send a log message to fluentd (from outside the minikube)

```bash
curl -X POST -d 'json={"action":"login","user":2, "street": "dance"}'  http://192.168.49.2:32424/
```

and we should be able to see this log message on Kibana

![Untitled 3](https://user-images.githubusercontent.com/1638594/168428483-44513f4e-f962-43bb-bb46-1b63b6fde9af.png)
