# gems

A gem source with builds of the `integration` branches of
[eb4x/vagrant-libvirt](https://github.com/eb4x/vagrant-libvirt) and
[eb4x/libvirt-ruby](https://github.com/eb4x/libvirt-ruby). These are not
official releases of either project. It also has
[vagrant-libvirt-names](https://github.com/eb4x/vagrant-libvirt-names).

```sh
vagrant plugin install vagrant-libvirt --plugin-source https://eb4x.github.io/gems/
```

Vagrant remembers the source, so `vagrant plugin update` uses it too.

## Publishing

```sh
gh workflow run publish.yml --repo eb4x/gems
```

The `vagrant-libvirt` version goes up with every commit. For `ruby-libvirt`,
raise `PKG_VERSION` in the `Rakefile` on `integration` first, and for
`vagrant-libvirt-names`, `VERSION` in `version.rb`. Only the latest build of
each gem is kept.
