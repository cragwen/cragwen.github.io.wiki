# repo

https://github.com/nxp-imx/imx-manifest

repo init -u https://github.com/nxp-imx/imx-manifest -b imx-linux-kirkstone -m imx-5.15.71-2.2.0.xml

MACHINE=imx6sllevk DISTRO=fsl-imx-fb source ./imx-setup-release.sh -b build-imx6

bitbake core-image-minimal

