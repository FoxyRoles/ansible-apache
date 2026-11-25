# ansible-apache

Installs Apache 2 and commonly used modules from the
[Sury Apache APT repository](https://packages.sury.org/apache2/).

### Example playbook
```yaml
---
- hosts: myserver
  roles:
    - role: sunfoxcz.apache
```

## Mandatory variables

## Optinal variables (with their default values)

 * apache_mpm: event
 * apache_user: web
 * apache_group: web
 * apache_uid: 1001
 * apache_gid: 1001

## License

Licensed under MIT license. See [LICENSE](LICENSE.md) for details.
