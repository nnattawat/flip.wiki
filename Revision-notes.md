## upgrading to jQuery Flip <sub><sup>v1.1.0</sup></sub>

To upgrade from `v1.0.x` to `v1.1.x`, there are few things that changes:

* Front and back options are now jQuery object or selection string
* no more `$(el).data("flipped", false);` use `$(el).data('filp-model').isFlipped;`
