The [[Installation]] section of this documentation covers the installation procedure. This section covers specific topics in more detail. Please use the sidebar to pick a topic you would like to learn more about in more detail.

Some configuration variables are documented in the example configuration file and do not need any further documentation. This page covers some variables in more detail.

### `general.admin_password_hash`

Until nzyme implements a more sophisticated authentication model (multi-user accounts, SSO and other related features), there is only one account (*admin*) and a hard-coded password. Of course, we don't want to store the hardcoded password in plaintext somewhere, so we store the [SHA256](https://en.wikipedia.org/wiki/SHA-2) hash representation of it.

You can use any tool to create the SHA256 hash of your password. There are online tools that do it if you feel like pasting your password into them, but there is also an easy way to generate it on Linux. For example, if you want to use `secret` as your password (please don't), you could generate it like this:

```
$ echo -n secret | sha256sum
```

The `-n` flag is crucial because it instructs `echo` to not add a new line or line break at the end of the string. If you left it out, the line break would become a part of the SHA256 sum, and your passwords would never match.

See also: [[Authentication]]