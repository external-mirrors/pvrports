# pvrports
## Unofficial PostmarketOS repository for 5th Generation PowerVR devices

This unofficial repository has some tweaks to support GPU acceleration for 5th Generation PowerVR devices.

## Catalog

Our catalog only supports the Samsung Galaxy Tab 2 7.0 tablet (samsung-espresso3g), but more devices could be added in the future, as long as there are some active maintainer for it.

## Importing this repository

Importing this repository is easy, as long as you have pmbootstrap installed, up and running.

You just have to copy this content inside your pmbootstrap work repository (by default it is located in `$HOME/.local/var/pmbootstrap/cache_git/pmaports`)

After that, you will need to run `pmbootstrap init` again, and select one of the devices we offer support.

* Note: We also offer support for Samsung Galaxy Tab 2 7.0 WiFi variant, just select `samsung-espresso3g` in `pmbootstrap init`.

## Importing our custom package repository for easy upgrades

We offer a package called `pvrports-keys`, which imports an essential key for easy package upgrades, hosted in a custom repository (https://pvrports.antonialoytorrens.com).

You will have to add the following content into `/etc/apk/repositories`:

<pre>
https://pvrports.antonialoytorrens.com/pvrports/$PMOS_VERSION
</pre>

Where $PMOS_VERSION is the PostmarketOS version you run on your device (e.g.: v22.04, v21.12, etc.).

You can double-check the PostmarketOS version by running `/etc/issue` on the terminal, or in the *About* section on Gnome Settings / Plasma Settings).

---

If you already have a running system, you might want to install it directly by running `apk add --allow-untrusted pvrports-keys` and skip the entire section below.

## Extra packages

Some extra packages need to be selected when running the `pmbootstrap init` installation (see below, in "Extra packages" section).

The following UI are known to work with GPU acceleration:

### PostmarketOS v22.04, Alpine 3.16 (very experimental)

TODO: Patch the combined wlroots and phoc package, https://gitlab.com/pvrports/pvrports/-/merge_requests/6#note_963214328

#### Phosh

Phosh needs the non-free SGX binaries and a custom patched wlroots (0.14 version), which also has to be selected in `extra packages` prompt when running ´pmbootstrap´.

* <b>Extra packages</b>: pvrports-keys,mesa-pvr-dri-classic,sgx-ddk-um,sgx-ddk-um-openrc,sgx-ddk-um-ti443x,p-wlroots0.14

#### Plasma-Mobile

Plasma Mobile does not require any extra package apart from the non-free SGX binaries.

* <b>Extra packages</b>: pvrports-keys,mesa-pvr-dri-classic,sgx-ddk-um,sgx-ddk-um-openrc,sgx-ddk-um-ti443x

### PostmarketOS v21.12, Alpine 3.15 (recommended)

#### Phosh

Phosh needs the non-free SGX binaries and a custom patched wlroots (0.12 version), which also has to be selected in `extra packages` prompt when running ´pmbootstrap´.

* <b>Extra packages</b>: pvrports-keys,mesa-pvr-dri-classic,sgx-ddk-um,sgx-ddk-um-openrc,sgx-ddk-um-ti443x,p-wlroots0.12

#### Plasma-Mobile

Plasma Mobile does not require any extra package apart from the non-free SGX binaries.

* <b>Extra packages</b>: pvrports-keys,mesa-pvr-dri-classic,sgx-ddk-um,sgx-ddk-um-openrc,sgx-ddk-um-ti443x
