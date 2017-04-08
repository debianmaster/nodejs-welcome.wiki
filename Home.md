```sh
oc get pods -o wide --sort-by="{.spec.nodeName}"
oc get pods --template '{{range .items}}{{if eq .spec.nodeName "10.0.0.10"}}{{.metadata.name}}{{"\n"}}{{end}}}{{end}}'
```