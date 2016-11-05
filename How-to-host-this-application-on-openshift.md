```sh
oc create configmap dbconfig --from-file=./src/main/java/application.properties -n dev
oc edit configmap dbconfig
```
> Deployment config update

```yaml
      volumes:
        - name: dbconfig
          configMap:
            name: dbconfig
```

```yaml
          volumeMounts:
          - name: dbconfig
            mountPath: /deployments/jersey-mysql/WEB-INF/classes/props/
```
