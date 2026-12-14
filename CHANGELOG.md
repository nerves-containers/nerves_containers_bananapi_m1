# Changelog

This system has its own version numbers.

## v2.0.0

* Changes
  * Support Nerves 2
  * Update the Linux kernel from 6.6.108 to 6.18.67
  * Remove `rngd`, which newer kernels don't need
  * Enable the kernel options for legacy iptables and cgroup v1, which are opt-in on newer kernels

* Package updates
  * [nerves_system_br v1.35.5](https://github.com/nerves-project/nerves_system_br/releases/tag/v1.35.5)
  * Nerves toolchains 15.3.0

## v1.31.4

This is an important security/bug fix that addresses Erlang CVEs for the ssh
module (see Erlang release notes).

* Package updates
  * [nerves_system_br v1.31.7](https://github.com/nerves-project/nerves_system_br/releases/tag/v1.31.7). Also
    see [nerves_system_br v1.31.6](https://github.com/nerves-project/nerves_system_br/releases/tag/v1.31.6)

* Important derived package updates
  * [Erlang/OTP 27.3.4.3](https://erlang.org/download/OTP-27.3.4.3.README.md)
  * [Buildroot 2025.02.6](https://lore.kernel.org/buildroot/b051d400-debc-4269-975a-b2992eed8d61@rnout.be/T/)

## v1.30.1

This is a security/bug fix update.

* Updated dependencies
  * [Erlang/OTP 27.3.3](https://erlang.org/download/OTP-27.3.3.README)
  * [nerves_system_br v1.30.1](https://github.com/nerves-project/nerves_system_br/releases/tag/v1.30.1)

## v1.28.1

* Update nerves_system_br to v1.28.3
