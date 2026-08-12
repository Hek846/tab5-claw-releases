# tab5-claw-releases
Signed firmware release assets for tab5-claw devices; source remains in the private development repository.

`manifest.json` is the signed stable-device feed. Firmware binaries and an
identical manifest copy are attached to each stable GitHub Release. The feed is
verified on-device with the public P-256 key embedded in tab5-claw firmware;
this repository never contains the signing private key.
