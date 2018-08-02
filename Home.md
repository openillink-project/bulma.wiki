# About this repository

This repo is a fork of the [Bulma framework](https://bulma.io), used to simplify the preparation of customized themes for the OpenILLink software. The only difference between the fork and the original repository lies in the addition of customized `.scss` files in a [`custom`](/openillink-project/openillink-bulma/tree/master/custom) directory.

# Compiling files for OpenILLink
Updated `scss` files can be compiled for example using: 

    $ cd openillink-bulma/custom/
    $ sass openillink_bulma.scss:openillink_bulma.css --style compressed