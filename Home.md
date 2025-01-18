Welcome to the syngit-provider-gitlab wiki!

## Installation 💾

When using helm, the `providers.gitlab.enabled="true"` option must be specified.

For more fine-grained configuration, please follow the [Syngit installation guide - providers section](https://github.com/syngit-org/syngit/wiki/💾-Installation#git-providers).

## Usage details 📖

Features list:
- [Check the user authentication](#Check-the-user-authentication)

---

### Check the user authentication

This feature allows you to check if the `RemoteUser` object has been correctly configured. It can also be used to check if the network flows have been opened in the early stage (before creating a `RemoteSyncer` and trying to push some resources).

- **Usage**

Add the `gitlab.syngit.io/auth.test: "true"` annotation to the `RemoteUser` object. You can specify `gitlab.syngit.io/auth.insecure-skip-tls-verify: "true"` to skip the server certificate verification.

The `gitlab.syngit.io/auth.ca-bundle-secret-ref-name`'s value must reference a `Secret` (of type [`kubernetes.io/tls`](https://kubernetes.io/docs/concepts/configuration/secret/#tls-secrets)) in the same namespace. The CA bundle must be in the value of the `tls.crt` key.

If the skip tls verification is set to `false` (or not set) and the CA bundle secret ref is not set as well, then the CA bundle located in the namespace where syngit is installed will be used. The Secret in the syngit namespace must be named in the same form as `my-custom-server-fqdn-ca-cert` (eg. `gitlab.com-ca-cert`).

```yaml
apiVersion: syngit.io/v1beta2
kind: RemoteUser
metadata:
  annotations:
    gitlab.syngit.io/auth.test: "true"
    gitlab.syngit.io/auth.insecure-skip-tls-verify: "false"
    gitlab.syngit.io/auth.ca-bundle-secret-ref-name: "ca-bundle-name-in-same-namespace"
  ...
```

- **Result**

It will add information in the `status` of the `RemoteUser`. In the `status.conditions` list, a specific condition will be set describing the state of the authentication test and a detail message (can be useful in case of connection error).

```yaml
apiVersion: syngit.io/v1beta2
kind: RemoteUser
status:
  ...
  conditions:
    - lastTransitionTime: 2024-12-24T12:49:08Z
      message: Authentication was successful with the user damsien
      reason: AuthenticationSucceded
      status: True
      type: Authenticated
```

## Contribute 🤝

Every contributions is opened. The [Pull Request Checklist](https://github.com/syngit-org/syngit/wiki/%F0%9F%A4%9D-Contribute#Pull-Request-Checklist) is the same as the main Syngit project except for the tests and target branch part.

### Step to contribute

Run the Gitlab provider controller locally
```
make run
```

You can install cert-manager and syngit before running the provider.
```
make run-syngit
```

### Test & pre-commit-check

Since we have not implemented tests for this repo yet, every contribution needs to target the `dev` branch and a manual test will be performed by a maintainer.

## Roadmap 📜

- [x] Use the `gitBaseDomainFQDN` url to test the connection using `gitlab.syngit.io/auth.test`
- [x] Option to skip insecure tls using `gitlab.syngit.io/auth.test`
- [x] Option to specify a CA bundle using `gitlab.syngit.io/auth.test`
- [ ] Auto-create PR when a user push on a fork
- [ ] Auto-create fork if an user does not already have one