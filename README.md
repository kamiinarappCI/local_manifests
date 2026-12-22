Simple clone

```
git clone --depth=1 https://github.com/koyanagikahoCI/android_device_xiaomi_malachite.git .repo/local_manifests/malachite.xml
```
Then
```
repo sync -c --no-clone-bundle --no-tags --optimized-fetch --prune --force-sync -j$(nproc --all)
```
