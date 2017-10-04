The `jasmin-cloud` project defines what it requires from the underlying cloud platform in a series of interfaces that live in the [jasmin_cloud.provider.base module](https://github.com/cedadev/jasmin-cloud/blob/master/jasmin_cloud/provider/base.py).

While this should allow an adapter to be written for other cloud platforms, currently the only concrete implementation is for [Openstack](https://www.openstack.org/). The code for this implementation lives in the [jasmin_cloud.provider.openstack module](https://github.com/cedadev/jasmin-cloud/blob/master/jasmin_cloud/provider/openstack.py).
