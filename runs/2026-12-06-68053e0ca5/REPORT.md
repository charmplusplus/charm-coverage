# Charm++ and reconverse coverage

```
date: 2026-12-06 14:56:18 UTC
charm: 68053e0ca5
reconverse: ce7df001a9
compiler: /usr/bin/clang++ (Ubuntu clang version 21.1.8 (6ubuntu1))
build: /home/runner/work/charm/charm/reconverse-linux-x86_64-clang
shapes: 1 2
```

Tiers run: ci (61 directories, 1136 s); all (35 directories, 284 s); ex (85 directories, 946 s).
Measured over 194 binaries (every test and example program built, plus libreconverse). Charm++ libraries are static: a source no program links does not count at all (see "Compiled sources absent from every binary").

## Headline

**Charm++, all files (src/ and generated .decl.h/.def.h)**

| tier | lines covered / total | lines % | functions covered / total | functions % | regions covered / total | regions % |
|---|---|---|---|---|---|---|
| ci | 44883 / 100320 | 44.7% | 7597 / 25971 | 29.3% | 30400 / 71252 | 42.7% |
| ci+all | 46326 / 100367 | 46.2% | 8029 / 25973 | 30.9% | 31374 / 71309 | 44.0% |
| ci+all+ex | 47501 / 100366 | 47.3% | 8682 / 25973 | 33.4% | 31918 / 71321 | 44.8% |

**Charm++, hand-written files only (no .decl.h/.def.h)**

| tier | lines covered / total | lines % | functions covered / total | functions % | regions covered / total | regions % |
|---|---|---|---|---|---|---|
| ci | 33588 / 57260 | 58.7% | 5557 / 15831 | 35.1% | 26653 / 52369 | 50.9% |
| ci+all | 34646 / 57307 | 60.5% | 5921 / 15833 | 37.4% | 27458 / 52426 | 52.4% |
| ci+all+ex | 35184 / 57306 | 61.4% | 6420 / 15833 | 40.5% | 27795 / 52437 | 53.0% |

**Reconverse (contrib/reconverse)**

| tier | lines covered / total | lines % | functions covered / total | functions % | regions covered / total | regions % |
|---|---|---|---|---|---|---|
| ci | 5307 / 11802 | 45.0% | 553 / 1118 | 49.5% | 5492 / 10952 | 50.1% |
| ci+all | 5439 / 11802 | 46.1% | 571 / 1118 | 51.1% | 5628 / 10952 | 51.4% |
| ci+all+ex | 5473 / 11802 | 46.4% | 577 / 1118 | 51.6% | 5646 / 10952 | 51.6% |

**Charm++ and reconverse together, hand-written only**

| tier | lines covered / total | lines % | functions covered / total | functions % | regions covered / total | regions % |
|---|---|---|---|---|---|---|
| ci | 38895 / 69062 | 56.3% | 6110 / 16949 | 36.0% | 32145 / 63321 | 50.8% |
| ci+all | 40085 / 69109 | 58.0% | 6492 / 16951 | 38.3% | 33086 / 63378 | 52.2% |
| ci+all+ex | 40657 / 69108 | 58.8% | 6997 / 16951 | 41.3% | 33441 / 63389 | 52.8% |

`ck-convcore-summary` over the ci+all+ex lcov export (src/ck-core and contrib/reconverse/src, source paths only):

```
Summary ck (src/ck-core) (56 files):
	lines......: 78.7% (14888 of 18916 lines)
	functions..: 77.7% (1761 of 2265 functions)
Summary conv (contrib/reconverse/src) (48 files):
	lines......: 45.8% (5167 of 11277 lines)
	functions..: 52.5% (556 of 1060 functions)
```

## Per directory (ci+all+ex; ci for reference)

| directory | files | ci+all+ex lines covered / total | ci+all+ex % | ci lines covered / total | ci % |
|---|---|---|---|---|---|
| BUILD (generated in the build directory) | 1 | 2 / 2 | 100.0% | 2 / 2 | 100.0% |
| src/ck-core | 90 | 21230 / 38888 | 54.6% | 21043 / 38889 | 54.1% |
| src/ck-cp | 2 | 0 / 278 | 0.0% | 0 / 278 | 0.0% |
| src/ck-ldb | 77 | 11978 / 23010 | 52.1% | 11911 / 23010 | 51.8% |
| src/ck-perf | 17 | 2214 / 7602 | 29.1% | 2213 / 7602 | 29.1% |
| src/conv-ccs | 2 | 28 / 293 | 9.6% | 28 / 293 | 9.6% |
| src/conv-core | 10 | 965 / 4264 | 22.6% | 436 / 4216 | 10.3% |
| src/conv-ldb | 1 | 0 / 9 | 0.0% | 0 / 9 | 0.0% |
| src/conv-perf | 7 | 94 / 613 | 15.3% | 94 / 613 | 15.3% |
| src/libs/ck-libs/NDMeshStreamer | 6 | 909 / 2297 | 39.6% | 0 / 2297 | 0.0% |
| src/libs/ck-libs/allGather | 3 | 633 / 1470 | 43.1% | 0 / 1470 | 0.0% |
| src/libs/ck-libs/completion | 3 | 564 / 1143 | 49.3% | 564 / 1143 | 49.3% |
| src/libs/ck-libs/io | 7 | 2893 / 6656 | 43.5% | 2889 / 6656 | 43.4% |
| src/libs/ck-libs/metis | 40 | 2802 / 5878 | 47.7% | 2796 / 5878 | 47.6% |
| src/util | 27 | 3189 / 7963 | 40.0% | 2907 / 7964 | 36.5% |
| contrib/reconverse/include | 8 | 277 / 432 | 64.1% | 261 / 432 | 60.4% |
| contrib/reconverse/src | 48 | 5196 / 11370 | 45.7% | 5046 / 11370 | 44.4% |

### Per file: src/ck-core

| file | ci covered / total | ci % | ci+all+ex covered / total | ci+all+ex % |
|---|---|---|---|---|
| CkArray.decl.h [gen] | 197 / 474 | 41.6% | 199 / 474 | 42.0% |
| CkArray.def.h [gen] | 664 / 2183 | 30.4% | 664 / 2183 | 30.4% |
| CkCallback.decl.h [gen] | 53 / 187 | 28.3% | 53 / 187 | 28.3% |
| CkCallback.def.h [gen] | 259 / 845 | 30.7% | 259 / 845 | 30.7% |
| CkCheckpoint.decl.h [gen] | 92 / 314 | 29.3% | 92 / 314 | 29.3% |
| CkCheckpoint.def.h [gen] | 328 / 907 | 36.2% | 328 / 907 | 36.2% |
| CkCheckpointStatus.decl.h [gen] | 3 / 12 | 25.0% | 3 / 12 | 25.0% |
| CkCheckpointStatus.def.h [gen] | 4 / 39 | 10.3% | 4 / 39 | 10.3% |
| CkDyn.decl.h [gen] | 67 / 198 | 33.8% | 67 / 198 | 33.8% |
| CkDyn.def.h [gen] | 344 / 1108 | 31.0% | 344 / 1108 | 31.0% |
| CkFutures.decl.h [gen] | 38 / 177 | 21.5% | 38 / 177 | 21.5% |
| CkFutures.def.h [gen] | 115 / 237 | 48.5% | 115 / 237 | 48.5% |
| CkLocation.decl.h [gen] | 186 / 1612 | 11.5% | 189 / 1612 | 11.7% |
| CkLocation.def.h [gen] | 878 / 2070 | 42.4% | 878 / 2070 | 42.4% |
| CkMarshall.decl.h [gen] | 4 / 13 | 30.8% | 4 / 13 | 30.8% |
| CkMarshall.def.h [gen] | 40 / 55 | 72.7% | 40 / 55 | 72.7% |
| CkMemCheckpoint.decl.h [gen] | 0 / 412 | 0.0% | 0 / 412 | 0.0% |
| CkMemCheckpoint.def.h [gen] | 0 / 2543 | 0.0% | 0 / 2543 | 0.0% |
| CkMulticast.decl.h [gen] | 88 / 257 | 34.2% | 88 / 257 | 34.2% |
| CkMulticast.def.h [gen] | 509 / 1970 | 25.8% | 509 / 1970 | 25.8% |
| CkReduction.decl.h [gen] | 131 / 587 | 22.3% | 131 / 587 | 22.3% |
| CkReduction.def.h [gen] | 265 / 741 | 35.8% | 265 / 741 | 35.8% |
| CkSyncBarrier.decl.h [gen] | 40 / 161 | 24.8% | 40 / 161 | 24.8% |
| CkSyncBarrier.def.h [gen] | 136 / 389 | 35.0% | 136 / 389 | 35.0% |
| XArraySectionReducer.h | 44 / 49 | 89.8% | 44 / 49 | 89.8% |
| charm++.h | 225 / 435 | 51.7% | 238 / 435 | 54.7% |
| charm.h | 49 / 56 | 87.5% | 49 / 56 | 87.5% |
| ck.C | 1367 / 1713 | 79.8% | 1375 / 1713 | 80.3% |
| ck.h | 75 / 102 | 73.5% | 75 / 102 | 73.5% |
| ckarray.C | 1121 / 1448 | 77.4% | 1123 / 1448 | 77.6% |
| ckarray.h | 289 / 379 | 76.3% | 289 / 379 | 76.3% |
| ckarrayindex.h | 195 / 244 | 79.9% | 196 / 244 | 80.3% |
| ckarrayoptions.C | 172 / 179 | 96.1% | 172 / 179 | 96.1% |
| ckarrayoptions.h | 118 / 167 | 70.7% | 118 / 167 | 70.7% |
| ckcallback-ccs.h | 2 / 3 | 66.7% | 2 / 3 | 66.7% |
| ckcallback.C | 420 / 451 | 93.1% | 420 / 451 | 93.1% |
| ckcallback.h | 199 / 232 | 85.8% | 199 / 232 | 85.8% |
| ckcheckpoint.C | 510 / 603 | 84.6% | 510 / 603 | 84.6% |
| ckcheckpoint.h | 7 / 8 | 87.5% | 7 / 8 | 87.5% |
| ckcoro.h | 863 / 926 | 93.2% | 863 / 926 | 93.2% |
| ckcoro_core.h | 67 / 94 | 71.3% | 67 / 94 | 71.3% |
| ckdyn-impl.h | 11 / 11 | 100.0% | 11 / 11 | 100.0% |
| ckdyn.C | 1953 / 2438 | 80.1% | 1953 / 2438 | 80.1% |
| ckdyn.h | 7 / 7 | 100.0% | 7 / 7 | 100.0% |
| ckfutures.C | 334 / 354 | 94.4% | 334 / 354 | 94.4% |
| ckfutures.h | 73 / 79 | 92.4% | 73 / 79 | 92.4% |
| cklocation.C | 2383 / 2853 | 83.5% | 2404 / 2853 | 84.3% |
| cklocation.h | 160 / 191 | 83.8% | 175 / 191 | 91.6% |
| cklocnode.C | 376 / 445 | 84.5% | 376 / 445 | 84.5% |
| cklocnode.h | 13 / 14 | 92.9% | 13 / 14 | 92.9% |
| cklocrec.h | 19 / 19 | 100.0% | 19 / 19 | 100.0% |
| ckmarshall.h | 8 / 8 | 100.0% | 8 / 8 | 100.0% |
| ckmemcheckpoint.C | 4 / 682 | 0.6% | 4 / 682 | 0.6% |
| ckmemcheckpoint.h | 0 / 66 | 0.0% | 0 / 66 | 0.0% |
| ckmessage.h | 2 / 2 | 100.0% | 2 / 2 | 100.0% |
| ckmigratable.h | 6 / 9 | 66.7% | 6 / 9 | 66.7% |
| ckmulticast.C | 883 / 1036 | 85.2% | 887 / 1036 | 85.6% |
| ckmulticast.h | 10 / 11 | 90.9% | 10 / 11 | 90.9% |
| ckobjQ.h | 0 / 9 | 0.0% | 0 / 9 | 0.0% |
| ckrdma.C | 1258 / 1492 | 84.3% | 1280 / 1492 | 85.8% |
| ckrdma.h | 81 / 103 | 78.6% | 82 / 103 | 79.6% |
| ckreduction.C | 1085 / 1442 | 75.2% | 1113 / 1442 | 77.2% |
| ckreduction.h | 71 / 110 | 64.5% | 73 / 110 | 66.4% |
| cksection.h | 28 / 33 | 84.8% | 28 / 33 | 84.8% |
| ckstream.h | 9 / 65 | 13.8% | 43 / 65 | 66.2% |
| cksyncbarrier.C | 161 / 167 | 96.4% | 161 / 167 | 96.4% |
| cksyncbarrier.h | 25 / 27 | 92.6% | 25 / 27 | 92.6% |
| debug-charm.C | 1 / 8 | 12.5% | 1 / 8 | 12.5% |
| debug-charm.h | 0 / 5 | 0.0% | 0 / 5 | 0.0% |
| debug-message.C | 44 / 105 | 41.9% | 44 / 105 | 41.9% |
| envelope.h | 202 / 223 | 90.6% | 202 / 223 | 90.6% |
| init.C | 671 / 885 | 75.8% | 671 / 885 | 75.8% |
| init.h | 62 / 73 | 84.9% | 62 / 73 | 84.9% |
| main.C | 3 / 3 | 100.0% | 3 / 3 | 100.0% |
| middle-conv.h | 27 / 43 | 62.8% | 27 / 43 | 62.8% |
| mpi-interoperate.C | 81 / 192 | 42.2% | 81 / 192 | 42.2% |
| msgalloc.C | 104 / 109 | 95.4% | 104 / 109 | 95.4% |
| objid.h | 25 / 30 | 83.3% | 25 / 30 | 83.3% |
| qd.C | 155 / 181 | 85.6% | 155 / 181 | 85.6% |
| qd.h | 44 / 49 | 89.8% | 44 / 49 | 89.8% |
| readonly.h | 41 / 47 | 87.2% | 41 / 47 | 87.2% |
| register.C | 86 / 123 | 69.9% | 89 / 123 | 72.4% |
| register.h | 55 / 84 | 65.5% | 62 / 83 | 74.7% |
| sdag.C | 10 / 14 | 71.4% | 11 / 14 | 78.6% |
| sdag.h | 146 / 204 | 71.6% | 166 / 204 | 81.4% |
| stats.h | 31 / 71 | 43.7% | 31 / 71 | 43.7% |
| waitqd.C | 32 / 32 | 100.0% | 32 / 32 | 100.0% |
| waitqd.decl.h [gen] | 20 / 42 | 47.6% | 20 / 42 | 47.6% |
| waitqd.def.h [gen] | 78 / 112 | 69.6% | 78 / 112 | 69.6% |
| waitqd.h | 1 / 1 | 100.0% | 1 / 1 | 100.0% |

### Per file: contrib/reconverse/src

| file | ci covered / total | ci % | ci+all+ex covered / total | ci+all+ex % |
|---|---|---|---|---|
| backtrace.cpp | 40 / 73 | 54.8% | 40 / 73 | 54.8% |
| barrier.h | 11 / 18 | 61.1% | 11 / 18 | 61.1% |
| ccs/ccs-auth.cpp | 17 / 137 | 12.4% | 17 / 137 | 12.4% |
| ccs/ccs-client.cpp | 96 / 244 | 39.3% | 96 / 244 | 39.3% |
| ccs/ccs-server.cpp | 114 / 292 | 39.0% | 114 / 292 | 39.0% |
| ccs/conv-ccs.cpp | 135 / 297 | 45.5% | 135 / 297 | 45.5% |
| ccs/middle-ccs.cpp | 33 / 79 | 41.8% | 33 / 79 | 41.8% |
| ccs/sockRoutines.cpp | 203 / 448 | 45.3% | 203 / 448 | 45.3% |
| cldb.cpp | 13 / 16 | 81.2% | 13 / 16 | 81.2% |
| cldb.rand.cpp | 127 / 138 | 92.0% | 127 / 138 | 92.0% |
| cmi-shmem-common.h | 33 / 91 | 36.3% | 33 / 91 | 36.3% |
| cmirdmautils.cpp | 87 / 93 | 93.5% | 91 / 93 | 97.8% |
| cmishm.cpp | 8 / 167 | 4.8% | 8 / 167 | 4.8% |
| cmishmem.cpp | 58 / 450 | 12.9% | 58 / 450 | 12.9% |
| collectives.cpp | 485 / 541 | 89.6% | 485 / 541 | 89.6% |
| comm_backend/comm_backend_internal.cpp | 139 / 204 | 68.1% | 139 / 204 | 68.1% |
| comm_backend/comm_backend_internal.h | 2 / 29 | 6.9% | 2 / 29 | 6.9% |
| comm_backend/lci/comm_backend_lci.cpp | 574 / 823 | 69.7% | 574 / 823 | 69.7% |
| comm_backend/lci/comm_backend_lci.h | 9 / 16 | 56.2% | 9 / 16 | 56.2% |
| conv-conds.cpp | 136 / 141 | 96.5% | 136 / 141 | 96.5% |
| conv-rdma.cpp | 268 / 542 | 49.4% | 292 / 542 | 53.9% |
| conv-region-attach.cpp | 20 / 382 | 5.2% | 20 / 382 | 5.2% |
| conv-region-internal.h | 0 / 6 | 0.0% | 0 / 6 | 0.0% |
| conv-region-shm.cpp | 17 / 487 | 3.5% | 17 / 487 | 3.5% |
| conv-region.cpp | 95 / 1266 | 7.5% | 95 / 1266 | 7.5% |
| conv-taskq.cpp | 0 / 49 | 0.0% | 0 / 49 | 0.0% |
| conv-topology.cpp | 218 / 323 | 67.5% | 220 / 323 | 68.1% |
| convcore.cpp | 856 / 1501 | 57.0% | 870 / 1501 | 58.0% |
| converse_internal.h | 2 / 2 | 100.0% | 2 / 2 | 100.0% |
| cpuaffinity.cpp | 13 / 36 | 36.1% | 17 / 36 | 47.2% |
| futures.cpp | 4 / 70 | 5.7% | 4 / 70 | 5.7% |
| memory_usage.cpp | 25 / 71 | 35.2% | 25 / 71 | 35.2% |
| mempool.C | 370 / 489 | 75.7% | 370 / 489 | 75.7% |
| mempool.h | 6 / 6 | 100.0% | 6 / 6 | 100.0% |
| msgmgr.cpp | 0 / 91 | 0.0% | 0 / 91 | 0.0% |
| persist-comm.cpp | 35 / 422 | 8.3% | 35 / 422 | 8.3% |
| queue.h | 47 / 50 | 94.0% | 47 / 50 | 94.0% |
| queueing.cpp | 87 / 102 | 85.3% | 87 / 102 | 85.3% |
| random.cpp | 7 / 14 | 50.0% | 8 / 14 | 57.1% |
| scheduler.cpp | 81 / 102 | 79.4% | 81 / 102 | 79.4% |
| scheduler.h | 2 / 2 | 100.0% | 2 / 2 | 100.0% |
| scheduler_old.cpp | 0 / 237 | 0.0% | 0 / 237 | 0.0% |
| scheduler_randomized.cpp | 76 / 76 | 100.0% | 76 / 76 | 100.0% |
| scheduler_registered.cpp | 85 / 92 | 92.4% | 85 / 92 | 92.4% |
| scheduler_registry.cpp | 51 / 96 | 53.1% | 51 / 96 | 53.1% |
| scheduler_take.h | 59 / 59 | 100.0% | 59 / 59 | 100.0% |
| threads.cpp | 282 / 480 | 58.8% | 383 / 480 | 79.8% |
| uFcontext.h | 20 / 20 | 100.0% | 20 / 20 | 100.0% |

### Lowest 30 files with more than 100 lines (ci+all+ex)

| file | lines covered / total | % |
|---|---|---|
| contrib/reconverse/src/scheduler_old.cpp | 0 / 237 | 0.0% |
| src/ck-core/CkMemCheckpoint.decl.h [gen] | 0 / 412 | 0.0% |
| src/ck-core/CkMemCheckpoint.def.h [gen] | 0 / 2543 | 0.0% |
| src/ck-cp/PathHistory.decl.h [gen] | 0 / 182 | 0.0% |
| src/ck-perf/TraceControlPoints.decl.h [gen] | 0 / 137 | 0.0% |
| src/ck-perf/trace-controlPoints.C | 0 / 137 | 0.0% |
| src/libs/ck-libs/metis/libmetis/mincover.c | 0 / 161 | 0.0% |
| src/libs/ck-libs/metis/libmetis/separator.c | 0 / 106 | 0.0% |
| src/libs/ck-libs/metis/libmetis/sfm.c | 0 / 421 | 0.0% |
| src/util/simd.h | 0 / 161 | 0.0% |
| src/ck-core/ckmemcheckpoint.C | 4 / 682 | 0.6% |
| src/ck-ldb/DiffusionCostModel.C | 3 / 110 | 2.7% |
| contrib/reconverse/src/conv-region-shm.cpp | 17 / 487 | 3.5% |
| src/conv-perf/traceCore.C | 13 / 355 | 3.7% |
| src/conv-perf/charmProjections.C | 7 / 160 | 4.4% |
| contrib/reconverse/src/cmishm.cpp | 8 / 167 | 4.8% |
| contrib/reconverse/src/conv-region-attach.cpp | 20 / 382 | 5.2% |
| contrib/reconverse/src/conv-region.cpp | 95 / 1266 | 7.5% |
| contrib/reconverse/src/persist-comm.cpp | 35 / 422 | 8.3% |
| src/conv-core/memory-gnu-internal.C | 171 / 1851 | 9.2% |
| src/conv-ccs/ccs-builtins.C | 28 / 292 | 9.6% |
| src/ck-ldb/MetisLB.decl.h [gen] | 12 / 116 | 10.3% |
| src/ck-ldb/RecBipartLB.decl.h [gen] | 12 / 116 | 10.3% |
| src/ck-core/CkLocation.decl.h [gen] | 189 / 1612 | 11.7% |
| src/libs/ck-libs/metis/libmetis/debug.c | 36 / 303 | 11.9% |
| contrib/reconverse/src/ccs/ccs-auth.cpp | 17 / 137 | 12.4% |
| contrib/reconverse/src/cmishmem.cpp | 58 / 450 | 12.9% |
| src/util/partitioning_strategies.C | 40 / 305 | 13.1% |
| src/ck-perf/TraceProjections.def.h [gen] | 380 / 2467 | 15.4% |
| src/ck-ldb/CentralLB.def.h [gen] | 483 / 2564 | 18.8% |

## Compiled sources absent from every binary

116 of 256 source files the build compiles (from the CMake DependInfo.cmake lists; LCI and src/xlat-i, the host tool charmxi, left out) appear in no measured binary, either because no program links them or because they hold no instrumentable code in this configuration. They are in no denominator above.

```
BUILD/CMakeFiles/FortranCInterface/symbols/MYMODULE_mp_MYSUB-UPPER.c
BUILD/CMakeFiles/FortranCInterface/symbols/MYSUB-UPPER.c
BUILD/CMakeFiles/FortranCInterface/symbols/MY_MODULE_mp_MY_SUB-UPPER.c
BUILD/CMakeFiles/FortranCInterface/symbols/MY_SUB-UPPER.c
BUILD/CMakeFiles/FortranCInterface/symbols/_QMmy_modulePmy_sub.c
BUILD/CMakeFiles/FortranCInterface/symbols/_QMmymodulePmysub.c
BUILD/CMakeFiles/FortranCInterface/symbols/__module_my_module_my_sub.c
BUILD/CMakeFiles/FortranCInterface/symbols/__module_mymodule_mysub.c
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
BUILD/CMakeFiles/FortranCInterface/symbols/my_subSmy_module_.c
BUILD/CMakeFiles/FortranCInterface/symbols/my_sub_.c
BUILD/CMakeFiles/FortranCInterface/symbols/my_sub__.c
BUILD/CMakeFiles/FortranCInterface/symbols/mymoduleSmysub.c
BUILD/CMakeFiles/FortranCInterface/symbols/mymodule_MP_mysub.c
BUILD/CMakeFiles/FortranCInterface/symbols/mymodule_mp_mysub_.c
BUILD/CMakeFiles/FortranCInterface/symbols/mymodule_mysub_.c
BUILD/CMakeFiles/FortranCInterface/symbols/mysub.c
BUILD/CMakeFiles/FortranCInterface/symbols/mysubSmymodule_.c
BUILD/CMakeFiles/FortranCInterface/symbols/mysub_.c
BUILD/include/commitid.C
src/ck-core/ckIgetControl.C
src/ck-core/ckdevicechannel.C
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
| ci | tests/charm++/cxx_standard | run1p | ran nothing: the test target started no program |
| ci | tests/charm++/cxx_standard | run2p | ran nothing: the test target started no program |
| ci | tests/charm++/dynamic_insertion_deletion | run2p | ran nothing: testrun skipped every run (PEs not divisible by 2) |
| all | tests/charm++/collide | run1p | ran nothing: the test target started no program |
| all | tests/charm++/collide | run2p | ran nothing: the test target started no program |
| all | tests/campi | run1p | ran nothing: the test target started no program |
| all | tests/campi | run2p | ran nothing: the test target started no program |

## Test outcomes

Outcome (wall seconds). A run that fails or times out writes no profile, so its partial execution is not counted.

### Tier ci (61 directories)

| directory | build | run1p | run2p | note |
|---|---|---|---|---|
| tests/charm++/megatest | ok (91) | pass (3) | pass (5) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/simplearrayhello | ok (5) | pass (0) | pass (1) |  |
| tests/charm++/cxx_standard | ok (0) | pass (0) | pass (0) | run1p: ran nothing: the test target started no program; run2p: ran nothing: the test target started no program |
| tests/charm++/ckdyn | ok (9) | pass (7) | pass (18) |  |
| tests/charm++/anytime_migration | ok (5) | pass (0) | pass (1) |  |
| tests/charm++/amr_1d_simple | ok (5) | pass (0) | pass (2) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/dynamic_insertion | ok (5) | pass (1) | pass (2) |  |
| tests/charm++/dynamic_insertion_deletion | ok (5) | pass (0) | pass (0) | run2p: ran nothing: testrun skipped every run (PEs not divisible by 2) |
| tests/charm++/objid_insert | ok (5) | pass (2) | pass (9) |  |
| tests/charm++/objid_wide | ok (6) | pass (39) | pass (69) |  |
| tests/charm++/objid_migrate6 | ok (5) | pass (1) | pass (7) |  |
| tests/charm++/objid_loctable | ok (5) | pass (1) | pass (4) |  |
| tests/charm++/objid_recreate | ok (4) | pass (0) | pass (1) |  |
| tests/charm++/objid_detour | ok (4) | pass (1) | pass (2) |  |
| tests/charm++/objid_bindasync | ok (5) | pass (1) | pass (7) |  |
| tests/charm++/objid_boundmany | ok (5) | pass (4) | pass (12) |  |
| tests/charm++/io_sessions | ok (5) | pass (6) | pass (8) |  |
| tests/charm++/io_post_tag | ok (5) | pass (1) | pass (1) |  |
| tests/charm++/groupdep_creator | ok (4) | pass (1) | pass (5) |  |
| tests/charm++/objid_boundrecreate | ok (5) | pass (0) | pass (1) |  |
| tests/charm++/anytime_bcastred | ok (5) | pass (0) | pass (4) |  |
| tests/charm++/objloads | ok (5) | pass (12) | pass (13) |  |
| tests/charm++/delegation/multicast | ok (4) | pass (1) | pass (4) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/atsync_reduction | ok (5) | pass (3) | pass (20) |  |
| tests/charm++/threaded_redn | ok (4) | pass (0) | pass (2) |  |
| tests/charm++/reduction_migrate_ahead | ok (5) | pass (0) | pass (3) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/reduction_empty_kid | ok (5) | pass (0) | pass (2) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/bcast_epoch_wrap | ok (4) | pass (10) | pass (30) |  |
| tests/charm++/section_migrate | ok (5) | pass (5) | pass (22) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/mcast_remote | ok (5) | pass (1) | pass (2) |  |
| tests/charm++/load_balancing/migrate_then_atsync | ok (5) | pass (1) | pass (7) |  |
| tests/charm++/load_balancing/lbsweep | ok (5) | pass (9) | pass (43) |  |
| tests/charm++/load_balancing/meta_lb_test | ok (4) | pass (2) | pass (5) |  |
| tests/charm++/load_balancing/async_arrival | ok (5) | pass (8) | pass (42) |  |
| tests/charm++/load_balancing/ckpt_async | ok (6) | pass (1) | pass (6) |  |
| tests/charm++/xarray_section_reduction | ok (5) | pass (0) | pass (3) |  |
| tests/charm++/jacobi3d-coro | ok (7) | pass (1) | pass (7) |  |
| tests/charm++/ckcoro | ok (19) | pass (2) | pass (8) |  |
| tests/charm++/sparse-coro | ok (7) | pass (1) | pass (2) |  |
| tests/charm++/ckpt_restart | ok (6) | pass (7) | pass (13) |  |
| tests/charm++/ckpt_inflight | ok (4) | pass (3) | pass (10) |  |
| tests/charm++/restart_manual_lb | ok (5) | pass (1) | pass (4) |  |
| tests/charm++/arraymap_insert_abort | ok (5) | pass (1) | pass (12) |  |
| tests/charm++/qd | ok (11) | pass (7) | pass (13) |  |
| tests/charm++/within_node_bcast | ok (5) | pass (1) | pass (1) |  |
| tests/charm++/nodegroup_lookup | ok (5) | pass (1) | pass (3) |  |
| tests/charm++/zerocopy/zerocopy_with_qd | ok (5) | pass (8) | pass (10) |  |
| tests/charm++/zerocopy/direct_api | ok (5) | pass (0) | pass (2) |  |
| tests/charm++/zerocopy/large_bcast | ok (4) | pass (2) | pass (4) |  |
| tests/charm++/zerocopy/bcast_nonzero_root | ok (5) | pass (3) | pass (5) |  |
| tests/charm++/zerocopy/dereg_and_nodereg | ok (5) | pass (0) | pass (3) |  |
| tests/charm++/zerocopy/zc_post_async | ok (24) | pass (12) | pass (21) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/zerocopy/pup_buffer | ok (5) | pass (13) | pass (5) |  |
| tests/charm++/zerocopy/chare_post | ok (4) | pass (0) | pass (2) |  |
| tests/charm++/zerocopy/zc_send_noleak | ok (4) | pass (1) | pass (3) |  |
| tests/charm++/zerocopy/zc_post_noleak | ok (4) | pass (7) | pass (4) |  |
| tests/charm++/bcast_zcpup | ok (4) | pass (1) | pass (2) |  |
| tests/charm++/proxy_delctor | ok (4) | pass (1) | pass (2) |  |
| tests/charm++/bcast_priority | ok (5) | pass (1) | pass (3) |  |
| examples/charm++/user-driven-interop | ok (9) | pass (2) | pass (5) |  |
| examples/charm++/hello/local | ok (4) | pass (1) | pass (1) |  |

Counts: build ok: 61, run1p pass: 61, run2p pass: 61

### Tier all (35 directories)

| directory | build | run1p | run2p | note |
|---|---|---|---|---|
| tests/util | ok (2) | pass (0) | pass (1) |  |
| tests/charm++/alignment | ok (4) | pass (0) | pass (2) |  |
| tests/charm++/migratable_threads | ok (4) | pass (0) | pass (0) |  |
| tests/charm++/provisioning | ok (5) | pass (0) | pass (0) |  |
| tests/charm++/load_balancing/lb_test | ok (8) | pass (2) | pass (2) |  |
| tests/charm++/load_balancing/periodic_lb_broadcast_test | ok (5) | pass (1) | pass (2) |  |
| tests/charm++/load_balancing/lb_userdata_test | ok (7) | pass (1) | pass (1) |  |
| tests/charm++/load_balancing/memcontract | ok (4) | pass (0) | pass (1) |  |
| tests/charm++/delegation/1darray | ok (4) | pass (0) | pass (1) |  |
| tests/charm++/sdag | ok (5) | pass (1) | pass (1) |  |
| tests/charm++/ckAllocSysMsgTest | ok (4) | pass (2) | pass (5) |  |
| tests/charm++/method_templates | ok (7) | pass (0) | pass (1) |  |
| tests/charm++/demand_creation | ok (4) | pass (1) | pass (1) |  |
| tests/charm++/createhere_race | ok (4) | pass (0) | pass (2) |  |
| tests/charm++/startupTest | ok (5) | pass (6) | pass (9) |  |
| tests/charm++/topology | ok (4) | pass (0) | pass (2) |  |
| tests/charm++/io | ok (4) | pass (1) | pass (1) |  |
| tests/charm++/sparse | ok (5) | pass (0) | pass (1) |  |
| tests/charm++/reductionTesting/reductionTesting1D | ok (7) | pass (0) | pass (1) |  |
| tests/charm++/reductionTesting/reductionTesting2D | ok (7) | pass (0) | pass (1) |  |
| tests/charm++/reductionTesting/reductionTesting3D | ok (6) | pass (1) | pass (1) |  |
| tests/charm++/partitions | ok (4) | pass (1) | pass (2) |  |
| tests/charm++/charmxi_parsing | ok (21) | pass (1) | pass (7) |  |
| tests/charm++/zerocopy/zc_post_modify_size | ok (5) | pass (0) | pass (2) |  |
| tests/charm++/periodic | ok (4) | pass (7) | pass (7) |  |
| tests/charm++/bombard | ok (4) | pass (0) | pass (4) |  |
| tests/charm++/varTRAM | ok (5) | pass (0) | pass (1) |  |
| tests/charm++/amr_1d_random | ok (5) | pass (1) | pass (2) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/unbounded_migration | ok (5) | pass (0) | pass (1) |  |
| tests/charm++/objid_home | ok (5) | FAIL(rc=2) (1) | FAIL(rc=2) (2) | run1p: /usr/lib/gcc/x86_64-linux-gnu/15/../../../../include/c++/15/bits/stl_vector.h:1263: reference std::vector<long>::operator[](size_type) [_Tp = long, _Alloc = std::allocator<long>]: Assertion '__n < thi; run2p: /usr/lib/gcc/x86_64-linux-gnu/15/../../../../include/c++/15/bits/stl_vector.h:1263: reference std::vector<long>::operator[](size_type) [_Tp = long, _Alloc = std::allocator<long>]: Assertion '__n < thi |
| tests/charm++/objid_sections | ok (4) | pass (0) | pass (1) |  |
| tests/charm++/objid_bound | ok (5) | pass (1) | pass (3) |  |
| tests/charm++/objid_tranche | ok (5) | pass (1) | pass (4) |  |
| tests/charm++/collide | ok (0) | pass (0) | pass (0) | run1p: ran nothing: the test target started no program; run2p: ran nothing: the test target started no program |
| tests/campi | ok (0) | pass (0) | pass (0) | run1p: ran nothing: the test target started no program; run2p: ran nothing: the test target started no program |

Counts: build ok: 35, run1p FAIL: 1, run1p pass: 34, run2p FAIL: 1, run2p pass: 34

Directories with a test target that no aggregator Makefile reaches (not run in tier all): tests/campi/abort, tests/campi/calls, tests/campi/comms, tests/campi/jacobi3d, tests/campi/migrate, tests/campi/neighbor, tests/campi/pingpong, tests/campi/until, tests/charm++/bcast_copies, tests/charm++/cuda/d2dtest, tests/charm++/cuda/gpumigrate, tests/charm++/cuda/hapitest, tests/charm++/load_balancing/lb_test/predictor, tests/charm++/memckpt_rollback, tests/charm++/mpi-interop, tests/charm++/python, tests/charm++/randomTRAM3D, tests/charm++/zerocopy/large_p2p

### Tier ex (85 directories)

| directory | build | run1p | run2p | note |
|---|---|---|---|---|
| examples/charm++/allGather | ok (4) | pass (15) | pass (17) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| examples/charm++/allToAll | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/array_map | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/ckcallback | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/cksequence | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/completion | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/fib | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/fib-coro | ok (6) | pass (0) | pass (3) |  |
| examples/charm++/groupsection | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/heat1d-coro | ok (6) | pass (1) | pass (4) |  |
| examples/charm++/hello/3darray | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/hello/fancyarray | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/hello/darray | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/hello/dgroup | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/hello/group | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/hello/stl_array | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/hello/sdag | ok (5) | pass (0) | pass (2) |  |
| examples/charm++/hello/4darray | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/hello/nodegroup | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/hello/1darray | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/hello/xarraySection | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/immediateEntryMethod | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/integrate | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/integratePUPable | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/integrateArray | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/jacobi2d-1d-decomposition | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/jacobi2d-2d-decomposition | ok (6) | pass (0) | pass (1) |  |
| examples/charm++/jacobi3d-2d-decomposition | ok (6) | pass (0) | pass (2) |  |
| examples/charm++/kmeans | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/leanmd | ok (12) | pass (32) | pass (6) |  |
| examples/charm++/leanmd-coro | ok (16) | pass (68) | pass (18) |  |
| examples/charm++/load_balancing/hello | ok (5) | pass (2) | pass (3) |  |
| examples/charm++/load_balancing/stencil3d | ok (6) | pass (57) | pass (18) |  |
| examples/charm++/load_balancing/kNeighbor | ok (6) | pass (2) | pass (9) |  |
| examples/charm++/manyToMany | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/matmul | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/matmul-coro | ok (7) | pass (1) | pass (4) |  |
| examples/charm++/namespace | ok (11) | pass (0) | pass (0) |  |
| examples/charm++/piArray | ok (5) | pass (1) | pass (3) |  |
| examples/charm++/PUP/STLPUP | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/PUP/HeapPUP | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/PUP/seekBlock | ok (5) | pass (0) | pass (2) |  |
| examples/charm++/PUP/pupDisk | ok (5) | pass (0) | pass (3) |  |
| examples/charm++/PUP | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/NQueen | ok (13) | pass (14) | pass (7) |  |
| examples/charm++/reductions/simple_reduction | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/reductions/typed_reduction | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/reductions/allReduce | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/ring | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/rings | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/speeds | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/sync_square | ok (5) | pass (0) | pass (0) |  |
| examples/charm++/threaded_ring | ok (5) | pass (0) | pass (0) |  |
| examples/charm++/TRAM/aggregateRandomAccessArray | ok (5) | pass (1) | pass (1) |  |
| examples/charm++/TRAM/aggregateRandomAccessGroup | ok (5) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/unreg/simple_get | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/unreg/simple_put | ok (5) | pass (0) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/unreg/get_put_pingpong | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/prereg/simple_get | ok (5) | pass (0) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/prereg/simple_put | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/prereg/get_put_pingpong | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/reg/simple_get | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/reg/simple_put | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/reg/get_put_pingpong | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/misc/zcpy_immediate | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/entry_method_api/unreg/simpleZeroCopy | ok (6) | pass (0) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_api/unreg/stencil3d | ok (5) | pass (14) | pass (10) |  |
| examples/charm++/zerocopy/entry_method_api/prereg/simpleZeroCopy | ok (5) | pass (1) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_api/prereg/stencil3d | ok (5) | pass (14) | pass (8) |  |
| examples/charm++/zerocopy/entry_method_api/reg/simpleZeroCopy | ok (5) | pass (1) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_api/reg/stencil3d | ok (5) | pass (14) | pass (8) |  |
| examples/charm++/zerocopy/entry_method_api/misc/simpleVec | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/zerocopy/entry_method_bcast_api/unreg/simpleBcast | ok (5) | pass (4) | pass (4) |  |
| examples/charm++/zerocopy/entry_method_bcast_api/prereg/simpleBcast | ok (5) | pass (3) | pass (4) |  |
| examples/charm++/zerocopy/entry_method_bcast_api/reg/simpleBcast | ok (5) | pass (3) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_post_api/unreg/simpleZeroCopy | ok (6) | pass (1) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_post_api/prereg/simpleZeroCopy | ok (5) | pass (1) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_post_api/prereg/nodegroupTest | ok (5) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/entry_method_post_api/reg/simpleZeroCopy | ok (6) | pass (0) | pass (4) |  |
| examples/charm++/zerocopy/entry_method_post_api/reg/nodegroupTest | ok (5) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/entry_method_post_api/reg/multiplePostedBuffers | ok (6) | pass (0) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_bcast_post_api/unreg/simpleBcastPost | ok (5) | pass (0) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_bcast_post_api/prereg/simpleBcastPost | ok (5) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/entry_method_bcast_post_api/reg/simpleBcastPost | ok (5) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/large_readonly | ok (5) | pass (1) | pass (4) |  |

Counts: build ok: 85, run1p pass: 85, run2p pass: 85

Directories with a test target that no aggregator Makefile reaches (not run in tier ex): examples/ParFUM, examples/ParFUM/2Dexample, examples/ParFUM/TOPS_simple2D, examples/ParFUM/billion2D, examples/ParFUM/globalExample, examples/ParFUM/simple2D, examples/charm++/AMPI-interop, examples/charm++/PICS/ping, examples/charm++/TRAM/randomAccessArray, examples/charm++/TRAM/randomAccessGroup, examples/charm++/arraysection, examples/charm++/ckloop/simpleLoopBench, examples/charm++/cuda, examples/charm++/cuda/busywait, examples/charm++/cuda/gpudirect, examples/charm++/cuda/gpudirect/chantest, examples/charm++/cuda/gpudirect/jacobi2d, examples/charm++/cuda/gpudirect/jacobi2d-imbalance, examples/charm++/cuda/gpudirect/jacobi3d, examples/charm++/cuda/gpudirect/sdag, examples/charm++/cuda/gpudirect/verify, examples/charm++/cuda/hello, examples/charm++/cuda/matmul, examples/charm++/cuda/mempool, examples/charm++/cuda/qdtest, examples/charm++/cuda/resume_thread, examples/charm++/cuda/stencil2d, examples/charm++/cuda/vecadd, examples/charm++/f90charm, examples/charm++/f90charm/hello, examples/charm++/f90charm/hello2D, examples/charm++/f90charm/ldbDemo, examples/charm++/f90charm/ldbRedDemo, examples/charm++/f90charm/sdag-case, examples/charm++/future, examples/charm++/hello/1darraymsg, examples/charm++/hello/3dmultiarrays, examples/charm++/hello/dllarray, examples/charm++/lvServer, examples/charm++/mpi-charmcollide, examples/charm++/mpi-coexist, examples/charm++/openmp/simpleLoopBench, examples/charm++/shared_runtimes/kokkos/hello, examples/charm++/shared_runtimes/kokkos/vecadd, examples/charm++/shared_runtimes/openmp-offload/vecadd, examples/charm++/shared_runtimes/raja/hello, examples/charm++/shared_runtimes/raja/vecadd, examples/charm++/shrink_expand/jacobi2d-iter, examples/charm++/whenidle, examples/multiphaseSharedArrays, examples/multiphaseSharedArrays/matmul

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

- ci: llvm-cov warned that 30472 functions have mismatched data. Expected: every test defines its own `main` and handlers under common names, and header inlines exist in several binaries. To see which: `llvm-profdata show --all-functions <profdata> | grep ':$' | sort | uniq -d`.
- ci+all: llvm-cov warned that 31038 functions have mismatched data. Expected: every test defines its own `main` and handlers under common names, and header inlines exist in several binaries. To see which: `llvm-profdata show --all-functions <profdata> | grep ':$' | sort | uniq -d`.
- ci+all+ex: llvm-cov warned that 32926 functions have mismatched data. Expected: every test defines its own `main` and handlers under common names, and header inlines exist in several binaries. To see which: `llvm-profdata show --all-functions <profdata> | grep ':$' | sort | uniq -d`.
- Denominators move between configurations (header instantiations, build options, which binaries were built), so compare percentages loosely and covered-line counts of one file where it matters.
- Files: report/<label>.profdata, report/<label>-report.txt (llvm-cov report, unmapped paths), report/<label>-summary.json, report/<label>.lcov, report/objects.txt, results-<tier>.tsv, vacuous-<tier>.tsv, logs/<tier>/.
