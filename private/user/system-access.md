# System Access

User management at OpenCUBE is managed via the identity management tool kanidm. During onboarding, you will receive an account, for which you need to set a password, 2FA, and an SSH publickey.

The OpenCUBE system can be accessed in two ways:

1. via SSH
2. via kubectl

## SSH

SSH access uses Login Containers. SSH into the OpenCUBE system with the SSH key you provided during onboarding:

```bash
ssh -p $PORT -i /path/to/key $NODE
```

In the current configuration (2026-09-04), access is possible from the OpenCUBE login. Example:

```bash
$ ssh -p 32223 -i ~/.ssh/id_ed25519 cn04
user@containerssh-user-abcde:~>
```

Refer to the [Login Containers](../containerssh/usage) page for more information.

## kubectl

The Kubernetes API of the OpenCUBE compute cluster is `https://api.compute.pt.horizon-opencube.eu`. It is reachable from the OpenCUBE login node, from login containers, and from the registered networks that may access the OpenCUBE services (the same as for the container registry). You log in with your OpenCUBE account (password and TOTP).

### What you need

- `kubectl` (version >= 1.36)
- `kubelogin`, also known as `oidc-login`, from [int128/kubelogin](https://github.com/int128/kubelogin)
- Your OpenCUBE user name, and the names of your groups (see [Namespaces](#namespaces))

> Note: Some Linux distributions ship a `kubelogin` from Azure as opposed to [int128/kubelogin](https://github.com/int128/kubelogin) The Azure version does not work for OpenCUBE! 

### Namespaces

Every user has access to two Kubernetes namespaces by default:

1. `ns-$OPENCUBE_USER`
2. `ns-group-$OPENCUBE_GROUPNAME`

The first namespace is meant as a "private" namespace for individual users. The second namespace can be used if Kubernetes resources need to be shared within a group. You cannot list the namespaces of the cluster; use your own namespace names directly.

### Installing kubectl and kubelogin

You can either use your local package manager or directly download the binaries.

#### Via Package Manager

First, install `kubectl` from your distribution or as described in the [Kubernetes documentation](https://kubernetes.io/docs/tasks/tools/).

Next, install the `kubectl` plugin manager [`krew`](https://krew.sigs.k8s.io/docs/user-guide/setup/install/) as per their install guide. 

Finally, install the `oidc-login` plugin:

```bash
kubectl krew install oidc-login
```

##### Homebrew

On macOS and Linux systems running homebrew, you can run:
```bash
brew install kubernetes-cli kubelogin
```

#### Without Package Manager

If you do not want to use a package manager, such as a container or the login node, then run the following script. This downloads both programs, checks them against the published checksums and installs them into `~/.local/bin`:

```bash
mkdir -p ~/.local/bin && export PATH=~/.local/bin:$PATH
os=$(uname -s | tr '[:upper:]' '[:lower:]')
arch=$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/')
sha256() { if command -v sha256sum >/dev/null; then sha256sum "$@"; else shasum -a 256 "$@"; fi; }
cd "$(mktemp -d)"

k=v1.37.4
curl -fsSLO https://dl.k8s.io/release/$k/bin/$os/$arch/kubectl
curl -fsSLO https://dl.k8s.io/release/$k/bin/$os/$arch/kubectl.sha256
echo "$(cat kubectl.sha256)  kubectl" > kubectl.sha256sum
sha256 -c kubectl.sha256sum && install -m 0755 kubectl ~/.local/bin/kubectl

v=v1.36.5
curl -fsSLO https://github.com/int128/kubelogin/releases/download/$v/kubelogin_${os}_$arch.zip
curl -fsSLO https://github.com/int128/kubelogin/releases/download/$v/kubelogin_${os}_$arch.zip.sha256
sha256 -c kubelogin_${os}_$arch.zip.sha256 && unzip -o -q kubelogin_${os}_$arch.zip kubelogin \
  && install -m 0755 kubelogin ~/.local/bin/kubectl-oidc_login
cd -
```

If `~/.local/bin` is not yet on your `PATH`, add `export PATH=~/.local/bin:$PATH` to your `~/.bashrc` (or `~/.zshrc`) and reload your shell or reimport your shell RC files.

Check both:

```bash
kubectl version --client
kubectl oidc-login --version
```

### Setup on your own computer

On a computer with a browser, `kubectl` opens the OpenCUBE login in the browser and receives the result directly. Replace the user name and run:

```bash
OPENCUBE_USER="..."    # your OpenCUBE user name

kubectl config set-cluster opencube \
    --server=https://api.compute.pt.horizon-opencube.eu

kubectl config set-credentials opencube-oidc \
    --exec-api-version=client.authentication.k8s.io/v1 \
    --exec-interactive-mode=Never \
    --exec-command=kubectl \
    --exec-arg=oidc-login \
    --exec-arg=get-token \
    --exec-arg=--oidc-issuer-url=https://idm.horizon-opencube.eu/oauth2/openid/kubernetes \
    --exec-arg=--oidc-client-id=kubernetes

kubectl config set-context opencube \
    --cluster=opencube \
    --user=opencube-oidc \
    --namespace=ns-$OPENCUBE_USER

kubectl config use-context opencube

kubectl auth whoami
```

`kubectl auth whoami` opens the OpenCUBE login in your browser (the URL is also printed). After you have logged in, `kubectl` continues by itself:

```bash
$ kubectl auth whoami
ATTRIBUTE   VALUE
Username    oidc:12346789-1234-1234-1234-1234567890AB
Groups      [oidc:group1 oidc:group2 system:authenticated]
```

> Note: Your user name as reported by `kubectl` is not your human-readable user name, but a UUID.

### Setup on the login node or in a login container

Without a browser on the same machine, `kubectl` prints the login URL, which you open in the browser on your own computer. After the login, the browser shows a page with a login code, which you paste into the terminal.
Manually install `kubectl` and `kubelogin` as described [above](#without-package-manager), replace the user name and run:

```bash
OPENCUBE_USER="..."    # your OpenCUBE user name

kubectl config set-cluster opencube \
    --server=https://api.compute.pt.horizon-opencube.eu

kubectl config set-credentials opencube-oidc \
    --exec-api-version=client.authentication.k8s.io/v1 \
    --exec-interactive-mode=IfAvailable \
    --exec-command=kubectl \
    --exec-arg=oidc-login \
    --exec-arg=get-token \
    --exec-arg=--oidc-issuer-url=https://idm.horizon-opencube.eu/oauth2/openid/kubernetes \
    --exec-arg=--oidc-client-id=kubernetes \
    --exec-arg=--grant-type=authcode-keyboard \
    --exec-arg=--oidc-redirect-url=https://api.compute.pt.horizon-opencube.eu/kubelogin/code \
    --exec-arg=--oidc-auth-request-extra-params=response_mode=fragment

kubectl config set-context opencube \
    --cluster=opencube \
    --user=opencube-oidc \
    --namespace=ns-$OPENCUBE_USER

kubectl config use-context opencube

kubectl auth whoami
```

`kubectl auth whoami` prints a login URL and waits at `Enter code:`. Open the URL in the browser on your computer and log in. The browser then shows a page with your login code: click **Copy** and paste the code at the `Enter code:` prompt. The code works only once and only for a few minutes.

```bash
$ kubectl auth whoami
Please visit the following URL in your browser: https://idm.horizon-opencube.eu/ui/oauth2?[...]
Enter code: <paste the code here>
ATTRIBUTE   VALUE
Username    oidc:12346789-1234-1234-1234-1234567890AB
Groups      [oidc:group1 oidc:group2 system:authenticated]
```

> Note: In a login container, the pre-installed `kubectl` already works without this setup, but only for your own namespace `ns-$OPENCUBE_USER`. Set up the login as above to also use your group namespaces.

### Logging in again

After a successful login, `kubectl` reuses the token until it expires and then renews it by itself. To log in again (e.g. as another user, or after your group memberships have changed), remove the cached tokens:

```bash
rm -rf ~/.kube/cache/oidc-login
```

## Next steps

For general information on scheduling workflows, refer to [Scheduling Workflows](../k8s/workflows). If you want to schedule an MPI workflow, refer to [MPI](../mpi/mpi).
For an overview of your cluster resources, refer to the cluster [Dashboard](../k8s/dashboard).