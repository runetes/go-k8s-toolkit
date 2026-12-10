# go-k8s-toolkit

Helpers for the code around `client-go` and `controller-runtime`. You can build a `*rest.Config`, wrap a client so that it refuses writes, parse and write manifests, and test against a fake or [kind](https://kind.sigs.k8s.io/) cluster.

Maturity: Experimental ([what that means](https://runetes.dev/#maturity)).

## Install

You need Go 1.22 or later. `KinD` also needs Docker and network access; it downloads the kind binary itself.

```sh
go get github.com/runetes/go-k8s-toolkit@latest
```

There is no tagged release, so this records a pseudo-version of `main`.

## Client, read-only mode and manifests

This program lists namespaces through a read-only client, then rewrites a manifest file:

```go
package main

import (
	"context"
	"log"
	"os"

	k8s "github.com/runetes/go-k8s-toolkit"
	v1 "k8s.io/api/core/v1"
	"k8s.io/apimachinery/pkg/runtime"
	"k8s.io/kubectl/pkg/scheme"
	"sigs.k8s.io/controller-runtime/pkg/client"
)

func main() {
	cfg, err := k8s.NewClientConfigBuilder().
		WithKubeConfigPath(""). // "" uses $KUBECONFIG, then ~/.kube/config
		WithContext("").        // "" uses the current context
		Build()
	if err != nil {
		log.Fatal(err)
	}
	c, err := client.New(cfg, client.Options{})
	if err != nil {
		log.Fatal(err)
	}
	ro := k8s.ReadOnlyClient(c) // Create, Update, Patch and Delete return an error
	if err := ro.List(context.Background(), &v1.NamespaceList{}); err != nil {
		log.Fatal(err)
	}

	f, err := os.Open("manifest.yaml")
	if err != nil {
		log.Fatal(err)
	}
	defer f.Close()
	objects, err := k8s.ParseUnstructured(f)
	if err != nil {
		log.Fatal(err)
	}
	out := []runtime.Object{}
	for _, o := range objects {
		o.SetNamespace("staging")
		out = append(out, o)
	}
	if err := k8s.SerialiseObjects(scheme.Scheme, os.Stdout, out...); err != nil {
		log.Fatal(err)
	}
}
```

## Test helpers

```go
package demo_test

import (
	"context"
	"testing"

	k8stest "github.com/runetes/go-k8s-toolkit/testutils"
	v1 "k8s.io/api/core/v1"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"sigs.k8s.io/controller-runtime/pkg/client/fake"
)

func TestNamespace(t *testing.T) {
	c := fake.NewClientBuilder().Build()
	ns := &v1.Namespace{ObjectMeta: metav1.ObjectMeta{Name: "demo"}}

	k8stest.CreateOrUpdateAll(t, context.Background(), c, ns)
	k8stest.RequireHasObject(t, c, ns)
	k8stest.AssertHasNoObject(t, c, &v1.Secret{
		ObjectMeta: metav1.ObjectMeta{Namespace: "demo", Name: "missing"},
	})
}
```

## Main functions

| Function | What it does |
| --- | --- |
| `NewClientConfigBuilder` | Chain `With...` options (context, server URL, impersonation, token file), then `Build`. |
| `ReadOnlyClient` | Refuses writes. `WithNoError()` makes them succeed silently without sending anything. |
| `ParseUnstructured`, `ParseKubernetesObjects` | YAML to unstructured or typed objects. |
| `SerialiseObjects`, `ToUnstructured`, `ToClientObject` | Write YAML and convert between object types. |
| `KinD.Start`, `KinD.Delete` | Create and remove a kind cluster, for example `k8s.DefaultKind.Start("it", "v1.29.2")`. |
| `testutils.CreateOrUpdateAll` | Apply objects in passes, so that dependencies between them resolve. |
| `testutils.AssertHasObject`, `AssertHasNoObject` | Check existence. `Require...` variants stop the test. |
| `testutils.FilterUnstructuredObjects` | Drop objects or extract fields with selectors such as `WithKind`. |

## Known limitations

- **`ReadOnlyClient` does not block `Apply`.** The library builds against controller-runtime 0.17, which has no `Apply`. If your module selects a version that has it (checked with 0.22.4), `ro.Apply` writes to the cluster. Use RBAC as your safety boundary.
- `KUBECONFIG` with several files separated by `:` is not supported: no file is loaded.
- In a pod with no kubeconfig, `WithServerURL` or `WithDefaultServerURL` gives you that URL with no service account credentials, and impersonation options are ignored when client-go falls back to the in-cluster configuration.
- `With...` methods of one builder share state. Call `NewClientConfigBuilder()` for each configuration.
- `WithTokenFile` reads a file next to the kubeconfig found through `$KUBECONFIG` or `$HOME`, byte for byte, trailing newline included.
- `CreateOrUpdateAll` replaces the content of existing objects. It can loop without delay until the test times out if one object keeps failing while another is updated on every pass.
- `KinD.Start` sets `KUBECONFIG` for the whole process and has no timeout while it waits for pods.
- `KinD` does not check the HTTP status of its download. After a failed one, delete `.kind/bin`.
- `KinDForVersion` ignores its argument and returns `DefaultKind`.

## Documentation

- <https://go-k8s-toolkit.runetes.dev/> (source: [`site/index.html`](site/index.html))
- <https://pkg.go.dev/github.com/runetes/go-k8s-toolkit> and [`/testutils`](https://pkg.go.dev/github.com/runetes/go-k8s-toolkit/testutils)

## Develop

```sh
go test -skip TestKind ./...   # no Docker needed
go test ./...                  # also creates a kind cluster, needs Docker
```

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

MIT, see [LICENSE](LICENSE) and [DISCLAIMER.md](DISCLAIMER.md). A community fork of [adevinta/go-k8s-toolkit](https://github.com/adevinta/go-k8s-toolkit), maintained by Runetes.
