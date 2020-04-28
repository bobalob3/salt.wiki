Dependencies/requirements are possible in salt.

The [rh site set up](https://github.com/bobalob3/salt/blob/master/salt/rhnet/rhnet_site_setup.sls) code is a good example. 

Here you can see three different requirements. Two based around other functions and the last one around the whole sls file.

```yaml
    - require:
      - user: rh-user
      - pkg: common_packages
      - sls: base_install.nodejs_package
```