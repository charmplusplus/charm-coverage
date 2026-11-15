# Charm++ and reconverse coverage

```
date: 2026-11-15 13:11:32 UTC
charm: db8320b08d
reconverse: bbb92e1c1c
compiler: /usr/bin/clang++ (Ubuntu clang version 18.1.3 (1ubuntu1))
build: /home/runner/work/charm/charm/reconverse-linux-x86_64-clang
shapes: 1 2
```

Tiers run: ci (47 directories, 933 s); all (33 directories, 256 s); ex (85 directories, 861 s).
Measured over 177 binaries (every test and example program built, plus libreconverse). Charm++ libraries are static: a source no program links does not count at all (see "Compiled sources absent from every binary").

## Headline

**Charm++, all files (src/ and generated .decl.h/.def.h)**

| tier | lines covered / total | lines % | functions covered / total | functions % | regions covered / total | regions % |
|---|---|---|---|---|---|---|
| ci | 40838 / 95264 | 42.9% | 7197 / 25789 | 27.9% | 25201 / 58712 | 42.9% |
| ci+all | 42303 / 95272 | 44.4% | 7645 / 25790 | 29.6% | 26118 / 58717 | 44.5% |
| ci+all+ex | 43603 / 95271 | 45.8% | 8305 / 25790 | 32.2% | 26704 / 58725 | 45.5% |

**Charm++, hand-written files only (no .decl.h/.def.h)**

| tier | lines covered / total | lines % | functions covered / total | functions % | regions covered / total | regions % |
|---|---|---|---|---|---|---|
| ci | 30136 / 54286 | 55.5% | 5252 / 16063 | 32.7% | 21899 / 42597 | 51.4% |
| ci+all | 31218 / 54294 | 57.5% | 5632 / 16064 | 35.1% | 22664 / 42602 | 53.2% |
| ci+all+ex | 31887 / 54293 | 58.7% | 6138 / 16064 | 38.2% | 23066 / 42609 | 54.1% |

**Reconverse (contrib/reconverse)**

| tier | lines covered / total | lines % | functions covered / total | functions % | regions covered / total | regions % |
|---|---|---|---|---|---|---|
| ci | 4857 / 8855 | 54.9% | 515 / 894 | 57.6% | 4185 / 7379 | 56.7% |
| ci+all | 4989 / 8855 | 56.3% | 533 / 894 | 59.6% | 4300 / 7379 | 58.3% |
| ci+all+ex | 5025 / 8855 | 56.7% | 538 / 894 | 60.2% | 4314 / 7379 | 58.5% |

**Charm++ and reconverse together, hand-written only**

| tier | lines covered / total | lines % | functions covered / total | functions % | regions covered / total | regions % |
|---|---|---|---|---|---|---|
| ci | 34993 / 63141 | 55.4% | 5767 / 16957 | 34.0% | 26084 / 49976 | 52.2% |
| ci+all | 36207 / 63149 | 57.3% | 6165 / 16958 | 36.4% | 26964 / 49981 | 53.9% |
| ci+all+ex | 36912 / 63148 | 58.5% | 6676 / 16958 | 39.4% | 27380 / 49988 | 54.8% |

`ck-convcore-summary` over the ci+all+ex lcov export (src/ck-core and contrib/reconverse/src, source paths only):

```
Summary ck (src/ck-core) (56 files):
	lines......: 77.5% (14311 of 18456 lines)
	functions..: 77.4% (1704 of 2201 functions)
Summary conv (contrib/reconverse/src) (44 files):
	lines......: 56.2% (4743 of 8432 lines)
	functions..: 62.1% (517 of 832 functions)
```

## Per directory (ci+all+ex; ci for reference)

| directory | files | ci+all+ex lines covered / total | ci+all+ex % | ci lines covered / total | ci % |
|---|---|---|---|---|---|
| BUILD (generated in the build directory) | 1 | 3 / 3 | 100.0% | 3 / 3 | 100.0% |
| src/ck-core | 90 | 20410 / 37908 | 53.8% | 20139 / 37909 | 53.1% |
| src/ck-cp | 2 | 0 / 278 | 0.0% | 0 / 278 | 0.0% |
| src/ck-ldb | 73 | 9535 / 18956 | 50.3% | 9466 / 18956 | 49.9% |
| src/ck-perf | 17 | 2221 / 7583 | 29.3% | 2220 / 7583 | 29.3% |
| src/conv-ccs | 2 | 28 / 293 | 9.6% | 28 / 293 | 9.6% |
| src/conv-core | 10 | 969 / 4263 | 22.7% | 440 / 4254 | 10.3% |
| src/conv-ldb | 1 | 0 / 9 | 0.0% | 0 / 9 | 0.0% |
| src/conv-perf | 7 | 94 / 613 | 15.3% | 94 / 613 | 15.3% |
| src/libs/ck-libs/NDMeshStreamer | 6 | 914 / 2297 | 39.8% | 0 / 2297 | 0.0% |
| src/libs/ck-libs/allGather | 3 | 631 / 1465 | 43.1% | 0 / 1465 | 0.0% |
| src/libs/ck-libs/completion | 3 | 564 / 1140 | 49.5% | 564 / 1140 | 49.5% |
| src/libs/ck-libs/io | 7 | 2897 / 6639 | 43.6% | 2895 / 6639 | 43.6% |
| src/libs/ck-libs/metis | 40 | 2154 / 5861 | 36.8% | 2105 / 5861 | 35.9% |
| src/util | 27 | 3183 / 7963 | 40.0% | 2884 / 7964 | 36.2% |
| contrib/reconverse/include | 7 | 274 / 399 | 68.7% | 257 / 399 | 64.4% |
| contrib/reconverse/src | 44 | 4751 / 8456 | 56.2% | 4600 / 8456 | 54.4% |

### Per file: src/ck-core

| file | ci covered / total | ci % | ci+all+ex covered / total | ci+all+ex % |
|---|---|---|---|---|
| CkArray.decl.h [gen] | 188 / 458 | 41.0% | 190 / 458 | 41.5% |
| CkArray.def.h [gen] | 618 / 2030 | 30.4% | 618 / 2030 | 30.4% |
| CkCallback.decl.h [gen] | 53 / 187 | 28.3% | 53 / 187 | 28.3% |
| CkCallback.def.h [gen] | 259 / 842 | 30.8% | 259 / 842 | 30.8% |
| CkCheckpoint.decl.h [gen] | 77 / 290 | 26.6% | 77 / 290 | 26.6% |
| CkCheckpoint.def.h [gen] | 268 / 731 | 36.7% | 268 / 731 | 36.7% |
| CkCheckpointStatus.decl.h [gen] | 3 / 12 | 25.0% | 3 / 12 | 25.0% |
| CkCheckpointStatus.def.h [gen] | 4 / 39 | 10.3% | 4 / 39 | 10.3% |
| CkDyn.decl.h [gen] | 67 / 198 | 33.8% | 67 / 198 | 33.8% |
| CkDyn.def.h [gen] | 344 / 1105 | 31.1% | 344 / 1105 | 31.1% |
| CkFutures.decl.h [gen] | 38 / 177 | 21.5% | 38 / 177 | 21.5% |
| CkFutures.def.h [gen] | 115 / 237 | 48.5% | 115 / 237 | 48.5% |
| CkLocation.decl.h [gen] | 186 / 1612 | 11.5% | 189 / 1612 | 11.7% |
| CkLocation.def.h [gen] | 878 / 2061 | 42.6% | 878 / 2061 | 42.6% |
| CkMarshall.decl.h [gen] | 4 / 13 | 30.8% | 4 / 13 | 30.8% |
| CkMarshall.def.h [gen] | 40 / 55 | 72.7% | 40 / 55 | 72.7% |
| CkMemCheckpoint.decl.h [gen] | 0 / 412 | 0.0% | 0 / 412 | 0.0% |
| CkMemCheckpoint.def.h [gen] | 0 / 2524 | 0.0% | 0 / 2524 | 0.0% |
| CkMulticast.decl.h [gen] | 88 / 257 | 34.2% | 88 / 257 | 34.2% |
| CkMulticast.def.h [gen] | 498 / 1962 | 25.4% | 498 / 1962 | 25.4% |
| CkReduction.decl.h [gen] | 131 / 587 | 22.3% | 131 / 587 | 22.3% |
| CkReduction.def.h [gen] | 265 / 741 | 35.8% | 265 / 741 | 35.8% |
| CkSyncBarrier.decl.h [gen] | 40 / 161 | 24.8% | 40 / 161 | 24.8% |
| CkSyncBarrier.def.h [gen] | 136 / 386 | 35.2% | 136 / 386 | 35.2% |
| XArraySectionReducer.h | 45 / 50 | 90.0% | 45 / 50 | 90.0% |
| charm++.h | 217 / 433 | 50.1% | 230 / 433 | 53.1% |
| charm.h | 48 / 56 | 85.7% | 48 / 56 | 85.7% |
| ck.C | 1269 / 1619 | 78.4% | 1279 / 1619 | 79.0% |
| ck.h | 71 / 95 | 74.7% | 71 / 95 | 74.7% |
| ckarray.C | 1104 / 1442 | 76.6% | 1118 / 1442 | 77.5% |
| ckarray.h | 243 / 355 | 68.5% | 243 / 355 | 68.5% |
| ckarrayindex.h | 195 / 244 | 79.9% | 196 / 244 | 80.3% |
| ckarrayoptions.C | 172 / 179 | 96.1% | 172 / 179 | 96.1% |
| ckarrayoptions.h | 118 / 168 | 70.2% | 118 / 168 | 70.2% |
| ckcallback-ccs.h | 2 / 3 | 66.7% | 2 / 3 | 66.7% |
| ckcallback.C | 422 / 457 | 92.3% | 422 / 457 | 92.3% |
| ckcallback.h | 199 / 235 | 84.7% | 199 / 235 | 84.7% |
| ckcheckpoint.C | 459 / 547 | 83.9% | 459 / 547 | 83.9% |
| ckcheckpoint.h | 7 / 8 | 87.5% | 7 / 8 | 87.5% |
| ckcoro.h | 862 / 926 | 93.1% | 862 / 926 | 93.1% |
| ckcoro_core.h | 67 / 94 | 71.3% | 67 / 94 | 71.3% |
| ckdyn-impl.h | 11 / 11 | 100.0% | 11 / 11 | 100.0% |
| ckdyn.C | 1947 / 2435 | 80.0% | 1947 / 2435 | 80.0% |
| ckdyn.h | 7 / 7 | 100.0% | 7 / 7 | 100.0% |
| ckfutures.C | 334 / 354 | 94.4% | 334 / 354 | 94.4% |
| ckfutures.h | 73 / 79 | 92.4% | 73 / 79 | 92.4% |
| cklocation.C | 2142 / 2553 | 83.9% | 2163 / 2553 | 84.7% |
| cklocation.h | 156 / 185 | 84.3% | 175 / 185 | 94.6% |
| cklocnode.C | 376 / 445 | 84.5% | 376 / 445 | 84.5% |
| cklocnode.h | 13 / 14 | 92.9% | 13 / 14 | 92.9% |
| cklocrec.h | 14 / 14 | 100.0% | 14 / 14 | 100.0% |
| ckmarshall.h | 8 / 8 | 100.0% | 8 / 8 | 100.0% |
| ckmemcheckpoint.C | 4 / 682 | 0.6% | 4 / 682 | 0.6% |
| ckmemcheckpoint.h | 0 / 66 | 0.0% | 0 / 66 | 0.0% |
| ckmessage.h | 2 / 2 | 100.0% | 2 / 2 | 100.0% |
| ckmigratable.h | 4 / 7 | 57.1% | 4 / 7 | 57.1% |
| ckmulticast.C | 876 / 1053 | 83.2% | 880 / 1053 | 83.6% |
| ckmulticast.h | 10 / 11 | 90.9% | 10 / 11 | 90.9% |
| ckobjQ.h | 0 / 9 | 0.0% | 0 / 9 | 0.0% |
| ckrdma.C | 1052 / 1481 | 71.0% | 1137 / 1481 | 76.8% |
| ckrdma.h | 79 / 103 | 76.7% | 82 / 103 | 79.6% |
| ckreduction.C | 1074 / 1438 | 74.7% | 1102 / 1438 | 76.6% |
| ckreduction.h | 71 / 110 | 64.5% | 73 / 110 | 66.4% |
| cksection.h | 28 / 33 | 84.8% | 28 / 33 | 84.8% |
| ckstream.h | 9 / 65 | 13.8% | 43 / 65 | 66.2% |
| cksyncbarrier.C | 161 / 167 | 96.4% | 161 / 167 | 96.4% |
| cksyncbarrier.h | 24 / 26 | 92.3% | 24 / 26 | 92.3% |
| debug-charm.C | 1 / 8 | 12.5% | 1 / 8 | 12.5% |
| debug-charm.h | 0 / 5 | 0.0% | 0 / 5 | 0.0% |
| debug-message.C | 44 / 105 | 41.9% | 44 / 105 | 41.9% |
| envelope.h | 184 / 223 | 82.5% | 184 / 223 | 82.5% |
| init.C | 645 / 856 | 75.4% | 647 / 856 | 75.6% |
| init.h | 62 / 73 | 84.9% | 62 / 73 | 84.9% |
| main.C | 3 / 3 | 100.0% | 3 / 3 | 100.0% |
| middle-conv.h | 27 / 43 | 62.8% | 27 / 43 | 62.8% |
| mpi-interoperate.C | 72 / 155 | 46.5% | 72 / 155 | 46.5% |
| msgalloc.C | 104 / 109 | 95.4% | 104 / 109 | 95.4% |
| objid.h | 25 / 30 | 83.3% | 25 / 30 | 83.3% |
| qd.C | 155 / 181 | 85.6% | 155 / 181 | 85.6% |
| qd.h | 44 / 49 | 89.8% | 44 / 49 | 89.8% |
| readonly.h | 41 / 47 | 87.2% | 41 / 47 | 87.2% |
| register.C | 86 / 123 | 69.9% | 89 / 123 | 72.4% |
| register.h | 55 / 84 | 65.5% | 62 / 83 | 74.7% |
| sdag.C | 8 / 8 | 100.0% | 8 / 8 | 100.0% |
| sdag.h | 146 / 204 | 71.6% | 166 / 204 | 81.4% |
| stats.h | 31 / 71 | 43.7% | 31 / 71 | 43.7% |
| waitqd.C | 32 / 32 | 100.0% | 32 / 32 | 100.0% |
| waitqd.decl.h [gen] | 20 / 42 | 47.6% | 20 / 42 | 47.6% |
| waitqd.def.h [gen] | 78 / 111 | 70.3% | 78 / 111 | 70.3% |
| waitqd.h | 1 / 1 | 100.0% | 1 / 1 | 100.0% |

### Per file: contrib/reconverse/src

| file | ci covered / total | ci % | ci+all+ex covered / total | ci+all+ex % |
|---|---|---|---|---|
| backtrace.cpp | 40 / 72 | 55.6% | 40 / 72 | 55.6% |
| barrier.h | 11 / 18 | 61.1% | 11 / 18 | 61.1% |
| ccs/ccs-auth.cpp | 17 / 137 | 12.4% | 17 / 137 | 12.4% |
| ccs/ccs-client.cpp | 96 / 244 | 39.3% | 96 / 244 | 39.3% |
| ccs/ccs-server.cpp | 114 / 292 | 39.0% | 114 / 292 | 39.0% |
| ccs/conv-ccs.cpp | 135 / 284 | 47.5% | 135 / 284 | 47.5% |
| ccs/middle-ccs.cpp | 33 / 79 | 41.8% | 33 / 79 | 41.8% |
| ccs/sockRoutines.cpp | 203 / 448 | 45.3% | 203 / 448 | 45.3% |
| cldb.cpp | 13 / 16 | 81.2% | 13 / 16 | 81.2% |
| cldb.rand.cpp | 128 / 138 | 92.8% | 128 / 138 | 92.8% |
| cmi-shmem-common.h | 33 / 97 | 34.0% | 33 / 97 | 34.0% |
| cmirdmautils.cpp | 87 / 93 | 93.5% | 91 / 93 | 97.8% |
| cmishm.cpp | 8 / 167 | 4.8% | 8 / 167 | 4.8% |
| cmishmem.cpp | 62 / 431 | 14.4% | 62 / 431 | 14.4% |
| collectives.cpp | 477 / 537 | 88.8% | 477 / 537 | 88.8% |
| comm_backend/comm_backend_internal.cpp | 116 / 150 | 77.3% | 116 / 150 | 77.3% |
| comm_backend/comm_backend_internal.h | 1 / 17 | 5.9% | 1 / 17 | 5.9% |
| comm_backend/lci/comm_backend_lci.cpp | 351 / 394 | 89.1% | 357 / 394 | 90.6% |
| comm_backend/lci/comm_backend_lci.h | 2 / 3 | 66.7% | 2 / 3 | 66.7% |
| conv-conds.cpp | 133 / 141 | 94.3% | 133 / 141 | 94.3% |
| conv-rdma.cpp | 248 / 384 | 64.6% | 267 / 384 | 69.5% |
| conv-taskq.cpp | 0 / 49 | 0.0% | 0 / 49 | 0.0% |
| conv-topology.cpp | 218 / 323 | 67.5% | 220 / 323 | 68.1% |
| convcore.cpp | 847 / 1466 | 57.8% | 861 / 1466 | 58.7% |
| converse_internal.h | 2 / 2 | 100.0% | 2 / 2 | 100.0% |
| cpuaffinity.cpp | 14 / 35 | 40.0% | 18 / 35 | 51.4% |
| futures.cpp | 4 / 70 | 5.7% | 4 / 70 | 5.7% |
| memory_usage.cpp | 25 / 71 | 35.2% | 25 / 71 | 35.2% |
| mempool.C | 370 / 489 | 75.7% | 370 / 489 | 75.7% |
| mempool.h | 6 / 6 | 100.0% | 6 / 6 | 100.0% |
| msgmgr.cpp | 0 / 91 | 0.0% | 0 / 91 | 0.0% |
| persist-comm.cpp | 35 / 422 | 8.3% | 35 / 422 | 8.3% |
| queue.h | 47 / 50 | 94.0% | 47 / 50 | 94.0% |
| queueing.cpp | 82 / 102 | 80.4% | 82 / 102 | 80.4% |
| random.cpp | 7 / 14 | 50.0% | 8 / 14 | 57.1% |
| scheduler.cpp | 71 / 95 | 74.7% | 71 / 95 | 74.7% |
| scheduler.h | 2 / 2 | 100.0% | 2 / 2 | 100.0% |
| scheduler_old.cpp | 0 / 215 | 0.0% | 0 / 215 | 0.0% |
| scheduler_randomized.cpp | 74 / 74 | 100.0% | 74 / 74 | 100.0% |
| scheduler_registered.cpp | 83 / 90 | 92.2% | 83 / 90 | 92.2% |
| scheduler_registry.cpp | 51 / 96 | 53.1% | 51 / 96 | 53.1% |
| scheduler_take.h | 52 / 52 | 100.0% | 52 / 52 | 100.0% |
| threads.cpp | 282 / 480 | 58.8% | 383 / 480 | 79.8% |
| uFcontext.h | 20 / 20 | 100.0% | 20 / 20 | 100.0% |

### Lowest 30 files with more than 100 lines (ci+all+ex)

| file | lines covered / total | % |
|---|---|---|
| contrib/reconverse/src/scheduler_old.cpp | 0 / 215 | 0.0% |
| src/ck-core/CkMemCheckpoint.decl.h [gen] | 0 / 412 | 0.0% |
| src/ck-core/CkMemCheckpoint.def.h [gen] | 0 / 2524 | 0.0% |
| src/ck-cp/PathHistory.decl.h [gen] | 0 / 182 | 0.0% |
| src/ck-perf/TraceControlPoints.decl.h [gen] | 0 / 137 | 0.0% |
| src/ck-perf/trace-controlPoints.C | 0 / 137 | 0.0% |
| src/libs/ck-libs/metis/libmetis/mincover.c | 0 / 161 | 0.0% |
| src/libs/ck-libs/metis/libmetis/separator.c | 0 / 106 | 0.0% |
| src/libs/ck-libs/metis/libmetis/sfm.c | 0 / 421 | 0.0% |
| src/util/simd.h | 0 / 161 | 0.0% |
| src/ck-core/ckmemcheckpoint.C | 4 / 682 | 0.6% |
| src/libs/ck-libs/metis/libmetis/balance.c | 7 / 344 | 2.0% |
| src/conv-perf/traceCore.C | 13 / 355 | 3.7% |
| src/conv-perf/charmProjections.C | 7 / 160 | 4.4% |
| contrib/reconverse/src/cmishm.cpp | 8 / 167 | 4.8% |
| contrib/reconverse/src/persist-comm.cpp | 35 / 422 | 8.3% |
| src/conv-core/memory-gnu-internal.C | 171 / 1851 | 9.2% |
| src/libs/ck-libs/metis/libmetis/mcutil.c | 15 / 159 | 9.4% |
| src/conv-ccs/ccs-builtins.C | 28 / 292 | 9.6% |
| src/ck-ldb/MetisLB.decl.h [gen] | 12 / 116 | 10.3% |
| src/ck-ldb/RecBipartLB.decl.h [gen] | 12 / 116 | 10.3% |
| src/libs/ck-libs/metis/libmetis/debug.c | 35 / 303 | 11.6% |
| src/ck-core/CkLocation.decl.h [gen] | 189 / 1612 | 11.7% |
| contrib/reconverse/src/ccs/ccs-auth.cpp | 17 / 137 | 12.4% |
| src/util/partitioning_strategies.C | 40 / 305 | 13.1% |
| contrib/reconverse/src/cmishmem.cpp | 62 / 431 | 14.4% |
| src/ck-perf/TraceProjections.def.h [gen] | 380 / 2450 | 15.5% |
| src/libs/ck-libs/metis/GKlib/gk_mkblas.h | 19 / 117 | 16.2% |
| src/ck-ldb/CentralLB.def.h [gen] | 403 / 2467 | 16.3% |
| src/ck-perf/trace-projections.h | 46 / 232 | 19.8% |

## Compiled sources absent from every binary

111 of 247 source files the build compiles (from the CMake DependInfo.cmake lists; LCI and src/xlat-i, the host tool charmxi, left out) appear in no measured binary, either because no program links them or because they hold no instrumentable code in this configuration. They are in no denominator above.

```
BUILD/CMakeFiles/FortranCInterface/symbols/MYMODULE_mp_MYSUB-UPPER.c
BUILD/CMakeFiles/FortranCInterface/symbols/MYSUB-UPPER.c
BUILD/CMakeFiles/FortranCInterface/symbols/MY_MODULE_mp_MY_SUB-UPPER.c
BUILD/CMakeFiles/FortranCInterface/symbols/MY_SUB-UPPER.c
BUILD/CMakeFiles/FortranCInterface/symbols/_QMmy_modulePmy_sub.c
BUILD/CMakeFiles/FortranCInterface/symbols/_QMmymodulePmysub.c
BUILD/CMakeFiles/FortranCInterface/symbols/__my_module_MOD_my_sub.c
BUILD/CMakeFiles/FortranCInterface/symbols/__my_module_NMOD_my_sub.c
BUILD/CMakeFiles/FortranCInterface/symbols/__my_module__my_sub.c
BUILD/CMakeFiles/FortranCInterface/symbols/__mymodule_MOD_mysub.c
BUILD/CMakeFiles/FortranCInterface/symbols/__mymodule_NMOD_mysub.c
BUILD/CMakeFiles/FortranCInterface/symbols/__mymodule__mysub.c
BUILD/CMakeFiles/FortranCInterface/symbols/my_moduleSmy_sub.c
BUILD/CMakeFiles/FortranCInterface/symbols/my_module_MP_my_sub.c
BUILD/CMakeFiles/FortranCInterface/symbols/my_module_mp_my_sub_.c
BUILD/CMakeFiles/FortranCInterface/symbols/my_module_my_sub_.c
BUILD/CMakeFiles/FortranCInterface/symbols/my_sub.c
BUILD/CMakeFiles/FortranCInterface/symbols/my_sub_.c
BUILD/CMakeFiles/FortranCInterface/symbols/my_sub__.c
BUILD/CMakeFiles/FortranCInterface/symbols/mymoduleSmysub.c
BUILD/CMakeFiles/FortranCInterface/symbols/mymodule_MP_mysub.c
BUILD/CMakeFiles/FortranCInterface/symbols/mymodule_mp_mysub_.c
BUILD/CMakeFiles/FortranCInterface/symbols/mymodule_mysub_.c
BUILD/CMakeFiles/FortranCInterface/symbols/mysub.c
BUILD/CMakeFiles/FortranCInterface/symbols/mysub_.c
BUILD/include/commitid.C
src/ck-core/ckIgetControl.C
src/ck-core/ckrdmadevice.C
src/ck-core/mpi-mainmodule.C
src/ck-cp/API-generator/cp_effects.C
src/ck-cp/arrayRedistributor.C
src/ck-cp/controlPoints.C
src/ck-cp/pathHistory.C
src/ck-ldb/EveryLB.C
src/ck-ldb/HybridBaseLB.C
src/ck-ldb/LButil.C
src/ck-ldb/Refiner.C
src/ck-ldb/RefinerTemp.C
src/ck-ldb/ScotchLB.C
src/ck-ldb/TempAwareRefineLB.C
src/ck-ldb/ckset.C
src/ck-ldb/lbdbf.C
src/ck-ldb/manager.C
src/ck-perf/trace-converse.C
src/ck-perf/trace-counter.C
src/ck-perf/trace-memory.C
src/ck-perf/trace-projector.C
src/ck-perf/trace-simple.C
src/ck-perf/trace-summary.C
src/ck-perf/tracec.C
src/ck-perf/tracef.C
src/ck-pics/picsautoperf.C
src/ck-pics/picsautoperfAPI.C
src/ck-pics/picsdecisiontree.C
src/ck-pics/picstreenode.C
src/ck-pics/trace-perf.C
src/conv-perf/converseProjections.C
src/conv-perf/machineProjections.C
src/libs/ck-libs/ckloop/CkLoop.C
src/libs/ck-libs/dummy/ckdummy.C
src/libs/ck-libs/metis/GKlib/b64.c
src/libs/ck-libs/metis/GKlib/blas.c
src/libs/ck-libs/metis/GKlib/csr.c
src/libs/ck-libs/metis/GKlib/evaluate.c
src/libs/ck-libs/metis/GKlib/fkvkselect.c
src/libs/ck-libs/metis/GKlib/fs.c
src/libs/ck-libs/metis/GKlib/getopt.c
src/libs/ck-libs/metis/GKlib/gkregex.c
src/libs/ck-libs/metis/GKlib/graph.c
src/libs/ck-libs/metis/GKlib/htable.c
src/libs/ck-libs/metis/GKlib/io.c
src/libs/ck-libs/metis/GKlib/itemsets.c
src/libs/ck-libs/metis/GKlib/omp.c
src/libs/ck-libs/metis/GKlib/pdb.c
src/libs/ck-libs/metis/GKlib/pqueue.c
src/libs/ck-libs/metis/GKlib/rw.c
src/libs/ck-libs/metis/GKlib/seq.c
src/libs/ck-libs/metis/GKlib/sort.c
src/libs/ck-libs/metis/GKlib/string.c
src/libs/ck-libs/metis/GKlib/tokenizer.c
src/libs/ck-libs/metis/GKlib/util.c
src/libs/ck-libs/metis/libmetis/compress.c
src/libs/ck-libs/metis/libmetis/contig.c
src/libs/ck-libs/metis/libmetis/frename.c
src/libs/ck-libs/metis/libmetis/kmetis.c
src/libs/ck-libs/metis/libmetis/kwayfm.c
src/libs/ck-libs/metis/libmetis/kwayrefine.c
src/libs/ck-libs/metis/libmetis/mesh.c
src/libs/ck-libs/metis/libmetis/meshpart.c
src/libs/ck-libs/metis/libmetis/minconn.c
src/libs/ck-libs/metis/libmetis/mmd.c
src/libs/ck-libs/metis/libmetis/ometis.c
src/libs/ck-libs/metis/libmetis/parmetis.c
src/libs/ck-libs/metis/libmetis/stat.c
src/libs/ck-libs/tcharm/compat_es.c
src/libs/ck-libs/tcharm/compat_funs.c
src/libs/ck-libs/tcharm/compat_fus.c
src/libs/ck-libs/tcharm/compat_ns.c
src/libs/ck-libs/tcharm/compat_regmm.c
src/libs/ck-libs/tcharm/compat_uns.c
src/libs/ck-libs/tcharm/compat_us.c
src/libs/ck-libs/tcharm/tcharm.C
src/libs/ck-libs/tcharm/tcharmmain.C
src/util/ckdll.C
src/util/ckimage.C
src/util/ckregex.C
src/util/cmirdmautils.C
src/util/crc32.C
src/util/pup_cmialloc.C
src/util/pup_paged.C
src/util/pup_toNetwork4.C
```

## Tests that ran nothing

A passing `make test` run that wrote no profile: the target started no program, or testrun skipped every run for this process count. These pass in CI without testing anything.

| tier | directory | run | reason |
|---|---|---|---|
| ci | tests/charm++/dynamic_insertion_deletion | run2p | ran nothing: testrun skipped every run (PEs not divisible by 2) |
| all | tests/charm++/collide | run1p | ran nothing: the test target started no program |
| all | tests/charm++/collide | run2p | ran nothing: the test target started no program |
| all | tests/campi | run1p | ran nothing: the test target started no program |
| all | tests/campi | run2p | ran nothing: the test target started no program |

## Test outcomes

Outcome (wall seconds). A run that fails or times out writes no profile, so its partial execution is not counted.

### Tier ci (47 directories)

| directory | build | run1p | run2p | note |
|---|---|---|---|---|
| tests/charm++/megatest | ok (59) | pass (4) | pass (7) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/simplearrayhello | ok (3) | pass (1) | pass (1) |  |
| tests/charm++/ckdyn | ok (6) | pass (13) | pass (15) |  |
| tests/charm++/anytime_migration | ok (3) | pass (0) | pass (2) |  |
| tests/charm++/amr_1d_simple | ok (4) | pass (1) | pass (3) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/dynamic_insertion | ok (4) | pass (1) | pass (5) |  |
| tests/charm++/dynamic_insertion_deletion | ok (3) | pass (1) | pass (0) | run2p: ran nothing: testrun skipped every run (PEs not divisible by 2) |
| tests/charm++/objid_insert | ok (4) | pass (5) | pass (12) |  |
| tests/charm++/objid_wide | ok (4) | pass (31) | pass (56) |  |
| tests/charm++/objid_migrate6 | ok (4) | pass (3) | pass (9) |  |
| tests/charm++/objid_loctable | ok (4) | pass (2) | pass (6) |  |
| tests/charm++/objid_recreate | ok (4) | pass (1) | pass (2) |  |
| tests/charm++/objid_detour | ok (3) | pass (1) | pass (3) |  |
| tests/charm++/objid_bindasync | ok (4) | pass (4) | pass (9) |  |
| tests/charm++/objid_boundmany | ok (3) | pass (8) | pass (16) |  |
| tests/charm++/io_sessions | ok (4) | pass (11) | pass (12) |  |
| tests/charm++/groupdep_creator | ok (4) | pass (3) | pass (8) |  |
| tests/charm++/objid_boundrecreate | ok (3) | pass (1) | pass (1) |  |
| tests/charm++/anytime_bcastred | ok (4) | pass (1) | pass (5) |  |
| tests/charm++/objloads | ok (4) | pass (12) | pass (14) |  |
| tests/charm++/delegation/multicast | ok (3) | pass (3) | pass (4) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/atsync_reduction | ok (4) | pass (10) | pass (26) |  |
| tests/charm++/threaded_redn | ok (4) | pass (1) | pass (3) |  |
| tests/charm++/reduction_migrate_ahead | ok (3) | pass (2) | pass (3) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/reduction_empty_kid | ok (3) | pass (1) | pass (1) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/section_migrate | ok (4) | pass (11) | pass (21) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/load_balancing/migrate_then_atsync | ok (4) | pass (3) | pass (9) |  |
| tests/charm++/load_balancing/lbsweep | ok (4) | pass (19) | pass (48) |  |
| tests/charm++/load_balancing/meta_lb_test | ok (4) | pass (3) | pass (7) |  |
| tests/charm++/xarray_section_reduction | ok (3) | pass (1) | pass (4) |  |
| tests/charm++/jacobi3d-coro | ok (5) | pass (4) | pass (10) |  |
| tests/charm++/ckcoro | ok (14) | pass (6) | pass (11) |  |
| tests/charm++/sparse-coro | ok (5) | pass (2) | pass (4) |  |
| tests/charm++/ckpt_restart | ok (4) | pass (14) | pass (16) |  |
| tests/charm++/arraymap_insert_abort | ok (3) | pass (3) | pass (13) |  |
| tests/charm++/qd | ok (8) | pass (9) | pass (15) |  |
| tests/charm++/within_node_bcast | ok (4) | pass (1) | pass (3) |  |
| tests/charm++/zerocopy/zerocopy_with_qd | ok (3) | pass (8) | pass (8) |  |
| tests/charm++/zerocopy/direct_api | ok (3) | pass (1) | pass (2) |  |
| tests/charm++/zerocopy/large_bcast | ok (3) | pass (1) | pass (4) |  |
| tests/charm++/zerocopy/bcast_nonzero_root | ok (3) | pass (2) | pass (5) |  |
| tests/charm++/zerocopy/dereg_and_nodereg | ok (4) | pass (1) | pass (4) |  |
| tests/charm++/zerocopy/zc_post_async | ok (17) | pass (8) | pass (19) |  |
| tests/charm++/zerocopy/pup_buffer | ok (4) | pass (5) | pass (5) |  |
| tests/charm++/bcast_zcpup | ok (3) | pass (1) | pass (4) |  |
| examples/charm++/user-driven-interop | ok (6) | pass (4) | pass (7) |  |
| examples/charm++/hello/local | ok (3) | pass (1) | pass (1) |  |

Counts: build ok: 47, run1p pass: 47, run2p pass: 47

### Tier all (33 directories)

| directory | build | run1p | run2p | note |
|---|---|---|---|---|
| tests/util | ok (1) | pass (0) | pass (2) |  |
| tests/charm++/alignment | ok (3) | pass (1) | pass (1) |  |
| tests/charm++/migratable_threads | ok (3) | pass (1) | pass (0) |  |
| tests/charm++/provisioning | ok (3) | pass (0) | pass (1) |  |
| tests/charm++/load_balancing/lb_test | ok (5) | pass (2) | pass (3) |  |
| tests/charm++/load_balancing/periodic_lb_broadcast_test | ok (4) | pass (1) | pass (3) |  |
| tests/charm++/load_balancing/lb_userdata_test | ok (5) | pass (1) | pass (1) |  |
| tests/charm++/delegation/1darray | ok (4) | pass (0) | pass (2) |  |
| tests/charm++/sdag | ok (4) | pass (1) | pass (2) |  |
| tests/charm++/ckAllocSysMsgTest | ok (3) | pass (3) | pass (6) |  |
| tests/charm++/method_templates | ok (5) | pass (1) | pass (1) |  |
| tests/charm++/demand_creation | ok (4) | pass (0) | pass (1) |  |
| tests/charm++/startupTest | ok (4) | pass (7) | pass (10) |  |
| tests/charm++/topology | ok (3) | pass (0) | pass (2) |  |
| tests/charm++/io | ok (3) | pass (1) | pass (1) |  |
| tests/charm++/sparse | ok (4) | pass (1) | pass (2) |  |
| tests/charm++/reductionTesting/reductionTesting1D | ok (4) | pass (1) | pass (1) |  |
| tests/charm++/reductionTesting/reductionTesting2D | ok (5) | pass (1) | pass (1) |  |
| tests/charm++/reductionTesting/reductionTesting3D | ok (5) | pass (0) | pass (2) |  |
| tests/charm++/partitions | ok (3) | pass (2) | pass (1) |  |
| tests/charm++/charmxi_parsing | ok (13) | pass (4) | pass (8) |  |
| tests/charm++/zerocopy/zc_post_modify_size | ok (4) | pass (1) | pass (2) |  |
| tests/charm++/periodic | ok (3) | pass (7) | pass (8) |  |
| tests/charm++/bombard | ok (4) | pass (1) | pass (5) |  |
| tests/charm++/varTRAM | ok (4) | pass (0) | pass (2) |  |
| tests/charm++/amr_1d_random | ok (3) | pass (2) | pass (4) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/unbounded_migration | ok (3) | pass (1) | pass (1) |  |
| tests/charm++/objid_home | ok (4) | pass (1) | pass (1) |  |
| tests/charm++/objid_sections | ok (4) | pass (0) | pass (2) |  |
| tests/charm++/objid_bound | ok (4) | pass (1) | pass (5) |  |
| tests/charm++/objid_tranche | ok (4) | pass (1) | pass (5) |  |
| tests/charm++/collide | ok (0) | pass (0) | pass (0) | run1p: ran nothing: the test target started no program; run2p: ran nothing: the test target started no program |
| tests/campi | ok (0) | pass (0) | pass (0) | run1p: ran nothing: the test target started no program; run2p: ran nothing: the test target started no program |

Counts: build ok: 33, run1p pass: 33, run2p pass: 33

Directories with a test target that no aggregator Makefile reaches (not run in tier all): tests/campi/abort, tests/campi/calls, tests/campi/comms, tests/campi/jacobi3d, tests/campi/migrate, tests/campi/neighbor, tests/campi/pingpong, tests/campi/until, tests/charm++/bcast_copies, tests/charm++/cuda/d2dtest, tests/charm++/cuda/gpumigrate, tests/charm++/cuda/hapitest, tests/charm++/load_balancing/lb_test/predictor, tests/charm++/memckpt_rollback, tests/charm++/mpi-interop, tests/charm++/python, tests/charm++/randomTRAM3D, tests/charm++/zerocopy/large_p2p

### Tier ex (85 directories)

| directory | build | run1p | run2p | note |
|---|---|---|---|---|
| examples/charm++/allGather | ok (4) | pass (12) | pass (15) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| examples/charm++/allToAll | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/array_map | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/ckcallback | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/cksequence | ok (3) | pass (1) | pass (2) |  |
| examples/charm++/completion | ok (3) | pass (1) | pass (2) |  |
| examples/charm++/fib | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/fib-coro | ok (5) | pass (1) | pass (4) |  |
| examples/charm++/groupsection | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/heat1d-coro | ok (5) | pass (2) | pass (5) |  |
| examples/charm++/hello/3darray | ok (3) | pass (1) | pass (2) |  |
| examples/charm++/hello/fancyarray | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/hello/darray | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/hello/dgroup | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/hello/group | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/hello/stl_array | ok (3) | pass (0) | pass (2) |  |
| examples/charm++/hello/sdag | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/hello/4darray | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/hello/nodegroup | ok (3) | pass (0) | pass (2) |  |
| examples/charm++/hello/1darray | ok (3) | pass (1) | pass (3) |  |
| examples/charm++/hello/xarraySection | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/immediateEntryMethod | ok (3) | pass (1) | pass (2) |  |
| examples/charm++/integrate | ok (3) | pass (0) | pass (2) |  |
| examples/charm++/integratePUPable | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/integrateArray | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/jacobi2d-1d-decomposition | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/jacobi2d-2d-decomposition | ok (5) | pass (0) | pass (2) |  |
| examples/charm++/jacobi3d-2d-decomposition | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/kmeans | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/leanmd | ok (8) | pass (20) | pass (5) |  |
| examples/charm++/leanmd-coro | ok (12) | pass (39) | pass (13) |  |
| examples/charm++/load_balancing/hello | ok (4) | pass (2) | pass (4) |  |
| examples/charm++/load_balancing/stencil3d | ok (5) | pass (71) | pass (26) |  |
| examples/charm++/load_balancing/kNeighbor | ok (4) | pass (4) | pass (10) |  |
| examples/charm++/manyToMany | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/matmul | ok (3) | pass (1) | pass (2) |  |
| examples/charm++/matmul-coro | ok (4) | pass (3) | pass (6) |  |
| examples/charm++/namespace | ok (7) | pass (0) | pass (1) |  |
| examples/charm++/piArray | ok (3) | pass (3) | pass (4) |  |
| examples/charm++/PUP/STLPUP | ok (3) | pass (1) | pass (3) |  |
| examples/charm++/PUP/HeapPUP | ok (4) | pass (1) | pass (3) |  |
| examples/charm++/PUP/seekBlock | ok (3) | pass (1) | pass (3) |  |
| examples/charm++/PUP/pupDisk | ok (4) | pass (1) | pass (3) |  |
| examples/charm++/PUP | ok (3) | pass (1) | pass (4) |  |
| examples/charm++/NQueen | ok (9) | pass (14) | pass (4) |  |
| examples/charm++/reductions/simple_reduction | ok (3) | pass (0) | pass (2) |  |
| examples/charm++/reductions/typed_reduction | ok (3) | pass (1) | pass (2) |  |
| examples/charm++/reductions/allReduce | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/ring | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/rings | ok (3) | pass (0) | pass (2) |  |
| examples/charm++/speeds | ok (3) | pass (0) | pass (2) |  |
| examples/charm++/sync_square | ok (3) | pass (1) | pass (0) |  |
| examples/charm++/threaded_ring | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/TRAM/aggregateRandomAccessArray | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/TRAM/aggregateRandomAccessGroup | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/unreg/simple_get | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/unreg/simple_put | ok (3) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/unreg/get_put_pingpong | ok (3) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/prereg/simple_get | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/prereg/simple_put | ok (3) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/prereg/get_put_pingpong | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/reg/simple_get | ok (3) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/reg/simple_put | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/reg/get_put_pingpong | ok (3) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/misc/zcpy_immediate | ok (3) | pass (2) | pass (2) |  |
| examples/charm++/zerocopy/entry_method_api/unreg/simpleZeroCopy | ok (4) | pass (1) | pass (4) |  |
| examples/charm++/zerocopy/entry_method_api/unreg/stencil3d | ok (4) | pass (9) | pass (9) |  |
| examples/charm++/zerocopy/entry_method_api/prereg/simpleZeroCopy | ok (4) | pass (1) | pass (4) |  |
| examples/charm++/zerocopy/entry_method_api/prereg/stencil3d | ok (4) | pass (9) | pass (9) |  |
| examples/charm++/zerocopy/entry_method_api/reg/simpleZeroCopy | ok (4) | pass (1) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_api/reg/stencil3d | ok (4) | pass (10) | pass (8) |  |
| examples/charm++/zerocopy/entry_method_api/misc/simpleVec | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/entry_method_bcast_api/unreg/simpleBcast | ok (4) | pass (2) | pass (4) |  |
| examples/charm++/zerocopy/entry_method_bcast_api/prereg/simpleBcast | ok (3) | pass (2) | pass (4) |  |
| examples/charm++/zerocopy/entry_method_bcast_api/reg/simpleBcast | ok (4) | pass (2) | pass (4) |  |
| examples/charm++/zerocopy/entry_method_post_api/unreg/simpleZeroCopy | ok (4) | pass (1) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_post_api/prereg/simpleZeroCopy | ok (4) | pass (2) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_post_api/prereg/nodegroupTest | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/entry_method_post_api/reg/simpleZeroCopy | ok (4) | pass (1) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_post_api/reg/nodegroupTest | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/entry_method_post_api/reg/multiplePostedBuffers | ok (4) | pass (1) | pass (4) |  |
| examples/charm++/zerocopy/entry_method_bcast_post_api/unreg/simpleBcastPost | ok (4) | pass (2) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_bcast_post_api/prereg/simpleBcastPost | ok (4) | pass (1) | pass (4) |  |
| examples/charm++/zerocopy/entry_method_bcast_post_api/reg/simpleBcastPost | ok (3) | pass (2) | pass (3) |  |
| examples/charm++/zerocopy/large_readonly | ok (3) | pass (2) | pass (5) |  |

Counts: build ok: 85, run1p pass: 85, run2p pass: 85

Directories with a test target that no aggregator Makefile reaches (not run in tier ex): examples/ParFUM, examples/ParFUM/2Dexample, examples/ParFUM/TOPS_simple2D, examples/ParFUM/billion2D, examples/ParFUM/globalExample, examples/ParFUM/simple2D, examples/charm++/AMPI-interop, examples/charm++/PICS/ping, examples/charm++/TRAM/randomAccessArray, examples/charm++/TRAM/randomAccessGroup, examples/charm++/arraysection, examples/charm++/ckloop/simpleLoopBench, examples/charm++/cuda, examples/charm++/cuda/busywait, examples/charm++/cuda/gpudirect, examples/charm++/cuda/gpudirect/jacobi2d, examples/charm++/cuda/gpudirect/jacobi2d-imbalance, examples/charm++/cuda/gpudirect/jacobi3d, examples/charm++/cuda/gpudirect/persistent, examples/charm++/cuda/gpudirect/sdag, examples/charm++/cuda/gpudirect/verify, examples/charm++/cuda/hello, examples/charm++/cuda/matmul, examples/charm++/cuda/mempool, examples/charm++/cuda/qdtest, examples/charm++/cuda/resume_thread, examples/charm++/cuda/stencil2d, examples/charm++/cuda/vecadd, examples/charm++/f90charm, examples/charm++/f90charm/hello, examples/charm++/f90charm/hello2D, examples/charm++/f90charm/ldbDemo, examples/charm++/f90charm/ldbRedDemo, examples/charm++/f90charm/sdag-case, examples/charm++/future, examples/charm++/hello/1darraymsg, examples/charm++/hello/3dmultiarrays, examples/charm++/hello/dllarray, examples/charm++/lvServer, examples/charm++/mpi-charmcollide, examples/charm++/mpi-coexist, examples/charm++/openmp/simpleLoopBench, examples/charm++/shared_runtimes/kokkos/hello, examples/charm++/shared_runtimes/kokkos/vecadd, examples/charm++/shared_runtimes/openmp-offload/vecadd, examples/charm++/shared_runtimes/raja/hello, examples/charm++/shared_runtimes/raja/vecadd, examples/charm++/shrink_expand/jacobi2d-iter, examples/charm++/whenidle, examples/multiphaseSharedArrays, examples/multiphaseSharedArrays/matmul

## Excluded directories (coverage/exclude.txt)

```
tests/ampi              # needs ./build AMPI: the charm++ target builds no ampicxx
examples/ampi           # needs ./build AMPI: no ampicxx
examples/collide        # needs ./build LIBS (collidecharm.h, libmodulecollidecharm) and AMPI (collidethread)
tests/charm++/longIdle  # does not build: reconverse has no CcdCallOnConditionOnPE (RECONVERSE_NA in tests/charm++/Makefile)
tests/charm++/io_read   # SIGSEGV with 1 and with 2 processes
examples/charm++/zerocopy/entry_method_post_api/unreg/nodegroupTest  # its test always runs 2 processes; unregistered zerocopy across processes aborts with "Network completion failed for peer rank 0"
```

## Notes

- ci: llvm-cov warned that 24847 functions have mismatched data. Expected: every test defines its own `main` and handlers under common names, and header inlines exist in several binaries. To see which: `llvm-profdata show --all-functions <profdata> | grep ':$' | sort | uniq -d`.
- ci+all: llvm-cov warned that 25351 functions have mismatched data. Expected: every test defines its own `main` and handlers under common names, and header inlines exist in several binaries. To see which: `llvm-profdata show --all-functions <profdata> | grep ':$' | sort | uniq -d`.
- ci+all+ex: llvm-cov warned that 26947 functions have mismatched data. Expected: every test defines its own `main` and handlers under common names, and header inlines exist in several binaries. To see which: `llvm-profdata show --all-functions <profdata> | grep ':$' | sort | uniq -d`.
- Denominators move between configurations (header instantiations, build options, which binaries were built), so compare percentages loosely and covered-line counts of one file where it matters.
- Files: report/<label>.profdata, report/<label>-report.txt (llvm-cov report, unmapped paths), report/<label>-summary.json, report/<label>.lcov, report/objects.txt, results-<tier>.tsv, vacuous-<tier>.tsv, logs/<tier>/.
