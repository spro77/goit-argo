# goit-argo

Kubernetes manifests deployed by Argo CD.

An ApplicationSet watches `namespace/*` in the `main` branch. Each directory becomes an Argo CD Application with the same name, and its manifests are deployed into the namespace of that name:

```
namespace/
├── application/
│   ├── ns.yaml
│   └── demo-nginx.yaml   # demo Deployment, 2 replicas
└── infra-tools/
    └── ns.yaml           # namespace of Argo CD itself
```

After a `git push`, Argo CD applies the change within a minute or two. It also removes resources deleted from Git and reverts manual changes in the cluster.

To add a namespace, create `namespace/<name>/` with its manifests and push it.

Argo CD is installed with Terraform: [goit-mlops, branch `lesson-7`](https://github.com/spro77/goit-mlops/tree/lesson-7).
