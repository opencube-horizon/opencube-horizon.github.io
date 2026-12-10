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

Refer to the [Login Containers](../../containerssh/usage) page for more information.

## kubectl

Access to Kubernetes resources is established via the `kubectl` utility. 

### Namespaces

Every user has access to two Kubernetes namespaces by default: 

1. `ns-$USERNAME`
2. `ns-group-$GROUPNAME`

The first namespace is meant as a "private" namespace for individual users. The second namespace can be used if kubernetes resources need to be shared within a group.

### Access from Login Container

After logging into a login container, the pre-installed `kubectl` is already fully configured to provide access to the `ns-$USERNAME` namespace.
Access to group namespaces requires a full login. Refer to [Non-Browser-based login](#non-browser-based-login) on how to set up a OIDC-login.

### Access via OIDC

Access from a local machine uses Open-ID Connect (OIDC) for authentication. `kubectl` supports the OAuth2-Flow, but requires an external plugin.

> Note: OIDC-based access requires either a valid token or a password+TOTP, which you receive during onboarding. TOTP might not yet be enabled for all accounts.

Install [`krew`](https://krew.sigs.k8s.io/) by following the official guide, which manages `kubectl` plugins.
Next, install `oidc-login` using krew:
```bash
kubectl krew install oidc-login
```

If on MacOS, you can also use Homebrew:
```bash
brew install kubelogin
```

Next, create a cluster, configure the OIDC credentials, create a context, and activate it. Make sure to pass in your K8s username which you received during onboarding:
```bash
K8S_USERNAME="..."

kubectl config set-cluster opencube \
	--server=https://api.compute.pt.horizon-opencube.eu

kubectl config set-credentials opencube-oidc \
	--exec-api-version=client.authentication.k8s.io/v1 \
	--exec-interactive-mode=Never \
	--exec-command=kubectl \
	--exec-arg=oidc-login \
	--exec-arg=get-token \
	--exec-arg="--oidc-issuer-url=https://idm.horizon-opencube.eu/oauth2/openid/kubernetes" \
	--exec-arg="--oidc-client-id=kubernetes" \
	--exec-arg="--skip-open-browser"

kubectl config set-context opencube \
	--cluster=opencube \
	--user=opencube-oidc \
	--namespace=ns-$K8S_USERNAME

kubectl config use-context opencube
```

You should now be able to log in:

```bash
% kubectl --user oidc --cluster virtual-talos auth whoami
Please visit the following URL in your browser: http://localhost:8000/
[.. follow the steps outlined in the browser ..]
ATTRIBUTE   VALUE
Username    oidc:12346789-1234-1234-1234-1234567890AB
Groups      [oidc:group1 oidc:group2 system:authenticated]
```

> Note: Your Username as reported by `kubectl` will _not_ be your human-readable username, but instead a UUID.


#### Non-Browser-based login

If you want to perform the full OIDC login inside a container or a remote server, use the following `opencube-oidc` credential configuration:

```bash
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
```

> Note: Install kubectl and kubelogin/oidc-login as per above.

Upon login, you will be given an URL to the OpenCUBE IDM, which you can open in your local browser. After finishing the IDM login flow, paste the code you will be prompted back into the terminal:

```bash
$ kubectl auth whoami
Please visit the following URL in your browser: https://idm.horizon-opencube.eu/[...]
Enter code: <enter-code-here>

ATTRIBUTE   VALUE
Username    oidc:12346789-1234-1234-1234-1234567890AB
Groups      [oidc:group1 oidc:group2 system:authenticated]
```