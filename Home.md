Welcome to the syngit-provider-gitlab wiki!

## Installation 💾

When using helm, the `providers.gitlab.enabled="true"` option must be specified.

For more fine-grained configuration, please follow the [Syngit installation guide - providers section](https://github.com/syngit-org/syngit/wiki/%F0%9F%92%BD-Installation#git-providers).

## Usage details 📖

Features list:
- [Check the user authentication](#Check-the-user-authentication)

---

### Check the user authentication

This feature allows you to check if the `RemoteUser` object has been correctly configured. It can also be used to check if the network flows have been opened in the early stage (before creating a `RemoteSyncer` and trying to push some resources).

- **Usage**

Add the `gitlab.syngit.io/auth.test: "true"` annotation to the `RemoteUser` object.

```yaml
apiVersion: syngit.io/v1beta2
kind: RemoteUser
metadata:
  annotations:
    gitlab.syngit.io/auth.test: "true"
  ...
spec:
  ...
```

- **Result**

It will add information in the `status` of the `RemoteUser`. In the `status.conditions` list, a specific condition will be set describing the state of the authentication test and a detail message (can be useful in case of connection error).

```yaml
apiVersion: syngit.io/v1beta2
kind: RemoteUser
metadata:
  annotations:
    gitlab.syngit.io/auth.test: "true"
  ...
spec:
  ...
status:
  conditions:
    - type: Authenticated
      status: True
      reason: AuthenticationSucceded
      message: Authentication was successful with the user damsien
      lastTransitionTime: 2024-12-24T12:49:08Z
```

## Roadmap 📜

- Use the `gitBaseDomainFQDN` url to test the connection using `gitlab.syngit.io/auth.test`
- Option to skip insecure tls using `gitlab.syngit.io/auth.test`
- Option to specify a CA bundle using `gitlab.syngit.io/auth.test`
- Auto-create PR when a user push on a fork
- Auto-create fork if an user does not already have one