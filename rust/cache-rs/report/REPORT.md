## `cache-rs` in Rust

![cache-rs report card](card.svg)

| | |
| --- | --- |
| Unit | `engine/cache.py` (Python) |
| Comparison | exact |
| Recorded cases matched | 3099 / 3099 |
| Speedup, call included | 1.8x (geometric mean) |
| Fallback to the original | 0.0% (0 of 3099 recorded cases) |
| Switched on | off |
| End state | bindings: the bindings stay as public API: version and document them |

| Function | Cases | Original per call | Rust per call | Speedup |
| --- | ---: | ---: | ---: | ---: |
| `response_status` | 396 | 770 ns | 632 ns | 1.2x |
| `is_cacheable_status` | 391 | 792 ns | 204 ns | 3.9x |
| `strip_uncacheable_headers` | 505 | 358 ns | 244 ns | 1.5x |
| `parse_ttl` | 1807 | 1.8 µs | 1.2 µs | 1.6x |

### Kept in Python

| Export | Where | Reason |
| --- | --- | --- |
| `default_cache_dir` | `engine/cache.py:50` | reads the environment ('os.environ'): the recording would hold this machine's value |
| `ResponseCache` | `engine/cache.py:164` | class: async or generator method 'get_async', public attribute 'disk_enabled', public attribute 'disk_hits', public attribute 'hits', public attribute 'misses', public class attribute 'parse_ttl' |

Measured with `rust-anything report` on AMD EPYC-Genoa Processor, 4 cores, Linux: `diff` replays every recorded case, `bench` times them on both sides as callers call them. Reproduce: `rust-anything diff` and `rust-anything bench` in the crate folder.
