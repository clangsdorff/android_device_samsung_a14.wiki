# Battery and memory

## Charging
- LineageOS health HAL with charging control. The charge limit uses the kernel's `batt_slate_mode` node.
- Fast charging is reported above 10.8 W.
- Device power profile for accurate battery usage stats.

## Memory
- 2 GB zram swap, enabled in `post-fs-data`.
- Swap readahead is disabled (`page-cluster 0`), zram has no seek cost.
- `ro.lmk.swap_compression_ratio=3` so lmkd accounts for compressed swap and does not kill apps too early.
