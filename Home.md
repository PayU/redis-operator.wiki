## PayU Redis Operator

Kubernetes operator that manages a Redis cluster.

* [Design and infrastructure](https://github.com/PayU/redis-operator/wiki/Design-and-infrastructure)
* [Configuration](https://github.com/PayU/Redis-Operator/wiki/Configuration)
* [Feature state](https://github.com/PayU/redis-operator/wiki/Feature-state)

---

Development prerequisites

* `kubebuilder`
  - **AUR**: [kubebuilder](https://aur.archlinux.org/packages/kubebuilder/)
  - **OSX**: the brew package only comes with the kubebuilder binary, but for running the project you also need `etcd`, `kube-apiserver` and `kubectl` binaries; download an [official release](https://github.com/kubernetes-sigs/kubebuilder/releases) then use `KUBEBUILDER_ASSETS` env variable to point to the bin directory

* `kind`
  - **AUR**: [kind](https://aur.archlinux.org/packages/kind/)
  - **brew**: [kind](https://formulae.brew.sh/formula/kind)

* `telepresence`
  - **AUR**: [telepresence](https://aur.archlinux.org/packages/telepresence/)
  - **brew**:
    ```
    brew cask install osxfuse
    brew install datawire/blackbird/telepresence
    ```

### Giant's shoulders

Kudos to all the people that make this project possible

- [kubebuilder](https://book.kubebuilder.io/)
- [Kubernetes](https://github.com/kubernetes/kubernetes)
- [Redis](https://github.com/redis/redis/)
- [kind](https://github.com/kubernetes-sigs/kind)
- [Telepresence](https://www.telepresence.io/)
- [CompileDaemon](https://github.com/githubnemo/CompileDaemon)