Welcome to the andocker wiki!

Based on [Anbox](https://anbox.io/) work but trying to move android image to Docker. Nope! It's not yet working :)

# Prerequisites
## Android Binder/Ashmem driver
See my [binder](https://github.com/vicamo/ppa_binder-linux) and [ashmem](https://github.com/vicamo/ppa_ashmem-linux).

    $ fakeroot debian/rules binary
    $ sudo dpkg -i ../*.deb

# Development
Fetch source code:

    $ repo init -b android-8.0.0_r1 https://android.googlesource.com/platform/manifest.git
    $ git clone -b omeisaurus-8.0.0_r1 https://github.com/andocker/platform_local_manifests.git .repo/local_manifests
    $ repo sync
Build:

    $ source build/envsetup.sh
    $ lunch andocker_x86_64-eng
    $ nice -n 19 ionice -c 3 make -j $(nproc) systemrootdockerimage

Run:

    $ docker run \
      --interactive --tty --rm \
      --name andocker \
      --device /dev/ashmem \
      --device /dev/binder \
      --device /dev/hwbinder \
      --device /dev/vndbinder \
      --cap-add SYS_ADMIN \
      --cap-add SYS_NICE \
      andocker/andocker-x86_64:eng-OPR6.170623.010