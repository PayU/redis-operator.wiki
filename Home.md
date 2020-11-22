## PayU Redis Operator

In-house made operator used to manage the Redis clusters built using [kubebuilder](https://book.kubebuilder.io/).

* [Design and infrastructure](todo)
* [Configuration](https://github.com/PayU/Redis-Operator/wiki/Configuration)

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