```sh
oc get pods -o wide --sort-by="{.spec.nodeName}"
oc get pods -o wide | grep node
```