# Charm++ and reconverse coverage

```
date: 2026-11-29 14:47:21 UTC
charm: 4be5988a74
reconverse: cdbc604650
compiler: /usr/bin/clang++ (Ubuntu clang version 21.1.8 (6ubuntu1))
build: /home/runner/work/charm/charm/reconverse-linux-x86_64-clang
shapes: 1 2
```

Tiers run: ci (59 directories, 906 s); all (34 directories, 243 s); ex (85 directories, 745 s).
Measured over 191 binaries (every test and example program built, plus libreconverse). Charm++ libraries are static: a source no program links does not count at all (see "Compiled sources absent from every binary").

## Headline

**Charm++, all files (src/ and generated .decl.h/.def.h)**

| tier | lines covered / total | lines % | functions covered / total | functions % | regions covered / total | regions % |
|---|---|---|---|---|---|---|
| ci | 41615 / 96014 | 43.3% | 7314 / 25481 | 28.7% | 27594 / 67835 | 40.7% |
| ci+all | 43071 / 96061 | 44.8% | 7747 / 25483 | 30.4% | 28572 / 67892 | 42.1% |
| ci+all+ex | 44309 / 96060 | 46.1% | 8400 / 25483 | 33.0% | 29132 / 67900 | 42.9% |

**Charm++, hand-written files only (no .decl.h/.def.h)**

| tier | lines covered / total | lines % | functions covered / total | functions % | regions covered / total | regions % |
|---|---|---|---|---|---|---|
| ci | 30772 / 54526 | 56.4% | 5345 / 15537 | 34.4% | 24007 / 49561 | 48.4% |
| ci+all | 31845 / 54573 | 58.4% | 5710 / 15539 | 36.7% | 24816 / 49618 | 50.0% |
| ci+all+ex | 32448 / 54572 | 59.5% | 6209 / 15539 | 40.0% | 25170 / 49625 | 50.7% |

**Reconverse (contrib/reconverse)**

| tier | lines covered / total | lines % | functions covered / total | functions % | regions covered / total | regions % |
|---|---|---|---|---|---|---|
| ci | 4956 / 9060 | 54.7% | 527 / 910 | 57.9% | 4888 / 8762 | 55.8% |
| ci+all | 5088 / 9060 | 56.2% | 545 / 910 | 59.9% | 5024 / 8762 | 57.3% |
| ci+all+ex | 5140 / 9060 | 56.7% | 551 / 910 | 60.5% | 5049 / 8762 | 57.6% |

**Charm++ and reconverse together, hand-written only**

| tier | lines covered / total | lines % | functions covered / total | functions % | regions covered / total | regions % |
|---|---|---|---|---|---|---|
| ci | 35728 / 63586 | 56.2% | 5872 / 16447 | 35.7% | 28895 / 58323 | 49.5% |
| ci+all | 36933 / 63633 | 58.0% | 6255 / 16449 | 38.0% | 29840 / 58380 | 51.1% |
| ci+all+ex | 37588 / 63632 | 59.1% | 6760 / 16449 | 41.1% | 30219 / 58387 | 51.8% |

`ck-convcore-summary` over the ci+all+ex lcov export (src/ck-core and contrib/reconverse/src, source paths only):

```
Summary ck (src/ck-core) (56 files):
	lines......: 78.6% (14607 of 18591 lines)
	functions..: 77.6% (1741 of 2243 functions)
Summary conv (contrib/reconverse/src) (44 files):
	lines......: 56.4% (4831 of 8564 lines)
	functions..: 62.0% (530 of 855 functions)
```

## Per directory (ci+all+ex; ci for reference)

| directory | files | ci+all+ex lines covered / total | ci+all+ex % | ci lines covered / total | ci % |
|---|---|---|---|---|---|
| BUILD (generated in the build directory) | 1 | 2 / 2 | 100.0% | 2 / 2 | 100.0% |
| src/ck-core | 90 | 20936 / 38563 | 54.3% | 20719 / 38564 | 53.7% |
| src/ck-cp | 2 | 0 / 278 | 0.0% | 0 / 278 | 0.0% |
| src/ck-ldb | 73 | 9589 / 19029 | 50.4% | 9520 / 19029 | 50.0% |
| src/ck-perf | 17 | 2214 / 7602 | 29.1% | 2213 / 7602 | 29.1% |
| src/conv-ccs | 2 | 28 / 293 | 9.6% | 28 / 293 | 9.6% |
| src/conv-core | 10 | 965 / 4264 | 22.6% | 436 / 4216 | 10.3% |
| src/conv-ldb | 1 | 0 / 9 | 0.0% | 0 / 9 | 0.0% |
| src/conv-perf | 7 | 94 / 613 | 15.3% | 94 / 613 | 15.3% |
| src/libs/ck-libs/NDMeshStreamer | 6 | 909 / 2297 | 39.6% | 0 / 2297 | 0.0% |
| src/libs/ck-libs/allGather | 3 | 631 / 1470 | 42.9% | 0 / 1470 | 0.0% |
| src/libs/ck-libs/completion | 3 | 566 / 1143 | 49.5% | 566 / 1143 | 49.5% |
| src/libs/ck-libs/io | 7 | 2887 / 6656 | 43.4% | 2885 / 6656 | 43.3% |
| src/libs/ck-libs/metis | 40 | 2284 / 5878 | 38.9% | 2244 / 5878 | 38.2% |
| src/util | 27 | 3204 / 7963 | 40.2% | 2908 / 7964 | 36.5% |
| contrib/reconverse/include | 7 | 275 / 399 | 68.9% | 259 / 399 | 64.9% |
| contrib/reconverse/src | 44 | 4865 / 8661 | 56.2% | 4697 / 8661 | 54.2% |

### Per file: src/ck-core

| file | ci covered / total | ci % | ci+all+ex covered / total | ci+all+ex % |
|---|---|---|---|---|
| CkArray.decl.h [gen] | 197 / 474 | 41.6% | 199 / 474 | 42.0% |
| CkArray.def.h [gen] | 664 / 2183 | 30.4% | 664 / 2183 | 30.4% |
| CkCallback.decl.h [gen] | 53 / 187 | 28.3% | 53 / 187 | 28.3% |
| CkCallback.def.h [gen] | 259 / 845 | 30.7% | 259 / 845 | 30.7% |
| CkCheckpoint.decl.h [gen] | 92 / 314 | 29.3% | 92 / 314 | 29.3% |
| CkCheckpoint.def.h [gen] | 330 / 907 | 36.4% | 330 / 907 | 36.4% |
| CkCheckpointStatus.decl.h [gen] | 3 / 12 | 25.0% | 3 / 12 | 25.0% |
| CkCheckpointStatus.def.h [gen] | 4 / 39 | 10.3% | 4 / 39 | 10.3% |
| CkDyn.decl.h [gen] | 67 / 198 | 33.8% | 67 / 198 | 33.8% |
| CkDyn.def.h [gen] | 346 / 1108 | 31.2% | 346 / 1108 | 31.2% |
| CkFutures.decl.h [gen] | 38 / 177 | 21.5% | 38 / 177 | 21.5% |
| CkFutures.def.h [gen] | 115 / 237 | 48.5% | 115 / 237 | 48.5% |
| CkLocation.decl.h [gen] | 186 / 1612 | 11.5% | 189 / 1612 | 11.7% |
| CkLocation.def.h [gen] | 880 / 2070 | 42.5% | 880 / 2070 | 42.5% |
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
| ck.C | 1365 / 1713 | 79.7% | 1373 / 1713 | 80.2% |
| ck.h | 75 / 102 | 73.5% | 75 / 102 | 73.5% |
| ckarray.C | 1115 / 1448 | 77.0% | 1132 / 1448 | 78.2% |
| ckarray.h | 289 / 379 | 76.3% | 289 / 379 | 76.3% |
| ckarrayindex.h | 195 / 244 | 79.9% | 196 / 244 | 80.3% |
| ckarrayoptions.C | 172 / 179 | 96.1% | 172 / 179 | 96.1% |
| ckarrayoptions.h | 118 / 167 | 70.7% | 118 / 167 | 70.7% |
| ckcallback-ccs.h | 2 / 3 | 66.7% | 2 / 3 | 66.7% |
| ckcallback.C | 420 / 451 | 93.1% | 420 / 451 | 93.1% |
| ckcallback.h | 199 / 232 | 85.8% | 199 / 232 | 85.8% |
| ckcheckpoint.C | 484 / 568 | 85.2% | 484 / 568 | 85.2% |
| ckcheckpoint.h | 7 / 8 | 87.5% | 7 / 8 | 87.5% |
| ckcoro.h | 863 / 926 | 93.2% | 863 / 926 | 93.2% |
| ckcoro_core.h | 67 / 94 | 71.3% | 67 / 94 | 71.3% |
| ckdyn-impl.h | 11 / 11 | 100.0% | 11 / 11 | 100.0% |
| ckdyn.C | 1949 / 2438 | 79.9% | 1949 / 2438 | 79.9% |
| ckdyn.h | 7 / 7 | 100.0% | 7 / 7 | 100.0% |
| ckfutures.C | 334 / 354 | 94.4% | 334 / 354 | 94.4% |
| ckfutures.h | 73 / 79 | 92.4% | 73 / 79 | 92.4% |
| cklocation.C | 2144 / 2564 | 83.6% | 2165 / 2564 | 84.4% |
| cklocation.h | 159 / 191 | 83.2% | 170 / 191 | 89.0% |
| cklocnode.C | 376 / 445 | 84.5% | 376 / 445 | 84.5% |
| cklocnode.h | 13 / 14 | 92.9% | 13 / 14 | 92.9% |
| cklocrec.h | 14 / 14 | 100.0% | 14 / 14 | 100.0% |
| ckmarshall.h | 8 / 8 | 100.0% | 8 / 8 | 100.0% |
| ckmemcheckpoint.C | 4 / 682 | 0.6% | 4 / 682 | 0.6% |
| ckmemcheckpoint.h | 0 / 66 | 0.0% | 0 / 66 | 0.0% |
| ckmessage.h | 2 / 2 | 100.0% | 2 / 2 | 100.0% |
| ckmigratable.h | 4 / 7 | 57.1% | 4 / 7 | 57.1% |
| ckmulticast.C | 883 / 1036 | 85.2% | 887 / 1036 | 85.6% |
| ckmulticast.h | 10 / 11 | 90.9% | 10 / 11 | 90.9% |
| ckobjQ.h | 0 / 9 | 0.0% | 0 / 9 | 0.0% |
| ckrdma.C | 1239 / 1490 | 83.2% | 1278 / 1490 | 85.8% |
| ckrdma.h | 81 / 103 | 78.6% | 82 / 103 | 79.6% |
| ckreduction.C | 1085 / 1442 | 75.2% | 1113 / 1442 | 77.2% |
| ckreduction.h | 71 / 110 | 64.5% | 73 / 110 | 66.4% |
| cksection.h | 28 / 33 | 84.8% | 28 / 33 | 84.8% |
| ckstream.h | 9 / 65 | 13.8% | 43 / 65 | 66.2% |
| cksyncbarrier.C | 161 / 167 | 96.4% | 161 / 167 | 96.4% |
| cksyncbarrier.h | 24 / 26 | 92.3% | 24 / 26 | 92.3% |
| debug-charm.C | 1 / 8 | 12.5% | 1 / 8 | 12.5% |
| debug-charm.h | 0 / 5 | 0.0% | 0 / 5 | 0.0% |
| debug-message.C | 44 / 105 | 41.9% | 44 / 105 | 41.9% |
| envelope.h | 184 / 223 | 82.5% | 184 / 223 | 82.5% |
| init.C | 670 / 884 | 75.8% | 670 / 884 | 75.8% |
| init.h | 62 / 73 | 84.9% | 62 / 73 | 84.9% |
| main.C | 3 / 3 | 100.0% | 3 / 3 | 100.0% |
| middle-conv.h | 27 / 43 | 62.8% | 27 / 43 | 62.8% |
| mpi-interoperate.C | 77 / 202 | 38.1% | 77 / 202 | 38.1% |
| msgalloc.C | 104 / 109 | 95.4% | 104 / 109 | 95.4% |
| objid.h | 25 / 30 | 83.3% | 25 / 30 | 83.3% |
| qd.C | 155 / 181 | 85.6% | 155 / 181 | 85.6% |
| qd.h | 44 / 49 | 89.8% | 44 / 49 | 89.8% |
| readonly.h | 41 / 47 | 87.2% | 41 / 47 | 87.2% |
| register.C | 86 / 123 | 69.9% | 89 / 123 | 72.4% |
| register.h | 55 / 84 | 65.5% | 62 / 83 | 74.7% |
| sdag.C | 10 / 14 | 71.4% | 11 / 14 | 78.6% |
| sdag.h | 144 / 204 | 70.6% | 166 / 204 | 81.4% |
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
| cmishmem.cpp | 58 / 434 | 13.4% | 58 / 434 | 13.4% |
| collectives.cpp | 485 / 541 | 89.6% | 485 / 541 | 89.6% |
| comm_backend/comm_backend_internal.cpp | 116 / 150 | 77.3% | 116 / 150 | 77.3% |
| comm_backend/comm_backend_internal.h | 1 / 17 | 5.9% | 1 / 17 | 5.9% |
| comm_backend/lci/comm_backend_lci.cpp | 411 / 491 | 83.7% | 427 / 491 | 87.0% |
| comm_backend/lci/comm_backend_lci.h | 2 / 3 | 66.7% | 2 / 3 | 66.7% |
| conv-conds.cpp | 133 / 141 | 94.3% | 133 / 141 | 94.3% |
| conv-rdma.cpp | 264 / 417 | 63.3% | 290 / 417 | 69.5% |
| conv-taskq.cpp | 0 / 49 | 0.0% | 0 / 49 | 0.0% |
| conv-topology.cpp | 218 / 323 | 67.5% | 220 / 323 | 68.1% |
| convcore.cpp | 848 / 1492 | 56.8% | 862 / 1492 | 57.8% |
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
| scheduler.cpp | 75 / 95 | 78.9% | 75 / 95 | 78.9% |
| scheduler.h | 2 / 2 | 100.0% | 2 / 2 | 100.0% |
| scheduler_old.cpp | 0 / 237 | 0.0% | 0 / 237 | 0.0% |
| scheduler_randomized.cpp | 76 / 76 | 100.0% | 76 / 76 | 100.0% |
| scheduler_registered.cpp | 85 / 92 | 92.4% | 85 / 92 | 92.4% |
| scheduler_registry.cpp | 51 / 96 | 53.1% | 51 / 96 | 53.1% |
| scheduler_take.h | 59 / 59 | 100.0% | 59 / 59 | 100.0% |
| threads.cpp | 280 / 480 | 58.3% | 381 / 480 | 79.4% |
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
| src/conv-perf/traceCore.C | 13 / 355 | 3.7% |
| src/conv-perf/charmProjections.C | 7 / 160 | 4.4% |
| contrib/reconverse/src/cmishm.cpp | 8 / 167 | 4.8% |
| contrib/reconverse/src/persist-comm.cpp | 35 / 422 | 8.3% |
| src/conv-core/memory-gnu-internal.C | 171 / 1851 | 9.2% |
| src/libs/ck-libs/metis/libmetis/mcutil.c | 15 / 159 | 9.4% |
| src/conv-ccs/ccs-builtins.C | 28 / 292 | 9.6% |
| src/ck-ldb/MetisLB.decl.h [gen] | 12 / 116 | 10.3% |
| src/ck-ldb/RecBipartLB.decl.h [gen] | 12 / 116 | 10.3% |
| src/ck-core/CkLocation.decl.h [gen] | 189 / 1612 | 11.7% |
| src/libs/ck-libs/metis/libmetis/debug.c | 36 / 303 | 11.9% |
| contrib/reconverse/src/ccs/ccs-auth.cpp | 17 / 137 | 12.4% |
| src/util/partitioning_strategies.C | 40 / 305 | 13.1% |
| contrib/reconverse/src/cmishmem.cpp | 58 / 434 | 13.4% |
| src/ck-perf/TraceProjections.def.h [gen] | 380 / 2467 | 15.4% |
| src/ck-ldb/CentralLB.def.h [gen] | 403 / 2488 | 16.2% |
| src/libs/ck-libs/metis/GKlib/gk_mkblas.h | 19 / 117 | 16.2% |
| src/ck-perf/trace-projections.h | 46 / 232 | 19.8% |
| src/ck-ldb/MetaBalancer.def.h [gen] | 343 / 1726 | 19.9% |

## Compiled sources absent from every binary

116 of 252 source files the build compiles (from the CMake DependInfo.cmake lists; LCI and src/xlat-i, the host tool charmxi, left out) appear in no measured binary, either because no program links them or because they hold no instrumentable code in this configuration. They are in no denominator above.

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

### Tier ci (59 directories)

| directory | build | run1p | run2p | note |
|---|---|---|---|---|
| tests/charm++/megatest | ok (69) | pass (2) | pass (5) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/simplearrayhello | ok (4) | pass (0) | pass (1) |  |
| tests/charm++/cxx_standard | ok (1) | pass (0) | pass (0) | run1p: ran nothing: the test target started no program; run2p: ran nothing: the test target started no program |
| tests/charm++/ckdyn | ok (7) | pass (7) | pass (15) |  |
| tests/charm++/anytime_migration | ok (4) | pass (0) | pass (1) |  |
| tests/charm++/amr_1d_simple | ok (4) | pass (1) | pass (2) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/dynamic_insertion | ok (4) | pass (1) | pass (2) |  |
| tests/charm++/dynamic_insertion_deletion | ok (4) | pass (1) | pass (0) | run2p: ran nothing: testrun skipped every run (PEs not divisible by 2) |
| tests/charm++/objid_insert | ok (4) | pass (2) | pass (9) |  |
| tests/charm++/objid_wide | ok (4) | pass (25) | pass (46) |  |
| tests/charm++/objid_migrate6 | ok (4) | pass (1) | pass (7) |  |
| tests/charm++/objid_loctable | ok (4) | pass (1) | pass (4) |  |
| tests/charm++/objid_recreate | ok (3) | pass (1) | pass (1) |  |
| tests/charm++/objid_detour | ok (4) | pass (0) | pass (3) |  |
| tests/charm++/objid_bindasync | ok (4) | pass (1) | pass (7) |  |
| tests/charm++/objid_boundmany | ok (4) | pass (4) | pass (13) |  |
| tests/charm++/io_sessions | ok (4) | pass (4) | pass (9) |  |
| tests/charm++/io_post_tag | ok (5) | pass (0) | pass (1) |  |
| tests/charm++/groupdep_creator | ok (4) | pass (1) | pass (6) |  |
| tests/charm++/objid_boundrecreate | ok (4) | pass (0) | pass (1) |  |
| tests/charm++/anytime_bcastred | ok (4) | pass (1) | pass (3) |  |
| tests/charm++/objloads | ok (5) | pass (12) | pass (13) |  |
| tests/charm++/delegation/multicast | ok (4) | pass (1) | pass (3) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/atsync_reduction | ok (5) | pass (3) | pass (19) |  |
| tests/charm++/threaded_redn | ok (4) | pass (1) | pass (2) |  |
| tests/charm++/reduction_migrate_ahead | ok (4) | pass (0) | pass (3) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/reduction_empty_kid | ok (3) | pass (1) | pass (1) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/bcast_epoch_wrap | ok (4) | pass (8) | pass (19) |  |
| tests/charm++/section_migrate | ok (4) | pass (5) | pass (21) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/mcast_remote | ok (4) | pass (1) | pass (2) |  |
| tests/charm++/load_balancing/migrate_then_atsync | ok (4) | pass (1) | pass (7) |  |
| tests/charm++/load_balancing/lbsweep | ok (4) | pass (7) | pass (35) |  |
| tests/charm++/load_balancing/meta_lb_test | ok (3) | pass (2) | pass (5) |  |
| tests/charm++/xarray_section_reduction | ok (3) | pass (0) | pass (2) |  |
| tests/charm++/jacobi3d-coro | ok (6) | pass (2) | pass (7) |  |
| tests/charm++/ckcoro | ok (15) | pass (2) | pass (9) |  |
| tests/charm++/sparse-coro | ok (5) | pass (1) | pass (2) |  |
| tests/charm++/ckpt_restart | ok (5) | pass (7) | pass (13) |  |
| tests/charm++/ckpt_inflight | ok (4) | pass (2) | pass (10) |  |
| tests/charm++/restart_manual_lb | ok (5) | pass (1) | pass (5) |  |
| tests/charm++/arraymap_insert_abort | ok (4) | pass (1) | pass (10) |  |
| tests/charm++/qd | ok (9) | pass (6) | pass (12) |  |
| tests/charm++/within_node_bcast | ok (4) | pass (0) | pass (2) |  |
| tests/charm++/nodegroup_lookup | ok (4) | pass (1) | pass (2) |  |
| tests/charm++/zerocopy/zerocopy_with_qd | ok (4) | pass (8) | pass (9) |  |
| tests/charm++/zerocopy/direct_api | ok (3) | pass (1) | pass (1) |  |
| tests/charm++/zerocopy/large_bcast | ok (4) | pass (2) | pass (4) |  |
| tests/charm++/zerocopy/bcast_nonzero_root | ok (4) | pass (2) | pass (5) |  |
| tests/charm++/zerocopy/dereg_and_nodereg | ok (4) | pass (1) | pass (2) |  |
| tests/charm++/zerocopy/zc_post_async | ok (20) | pass (12) | pass (21) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/zerocopy/pup_buffer | ok (4) | pass (4) | pass (4) |  |
| tests/charm++/zerocopy/chare_post | ok (4) | pass (1) | pass (1) |  |
| tests/charm++/zerocopy/zc_send_noleak | ok (4) | pass (0) | pass (3) |  |
| tests/charm++/zerocopy/zc_post_noleak | ok (4) | pass (4) | pass (3) |  |
| tests/charm++/bcast_zcpup | ok (4) | pass (0) | pass (2) |  |
| tests/charm++/proxy_delctor | ok (4) | pass (1) | pass (2) |  |
| tests/charm++/bcast_priority | ok (4) | pass (1) | pass (3) |  |
| examples/charm++/user-driven-interop | ok (7) | pass (3) | pass (4) |  |
| examples/charm++/hello/local | ok (4) | pass (0) | pass (1) |  |

Counts: build ok: 59, run1p pass: 59, run2p pass: 59

### Tier all (34 directories)

| directory | build | run1p | run2p | note |
|---|---|---|---|---|
| tests/util | ok (1) | pass (1) | pass (1) |  |
| tests/charm++/alignment | ok (4) | pass (0) | pass (1) |  |
| tests/charm++/migratable_threads | ok (4) | pass (0) | pass (0) |  |
| tests/charm++/provisioning | ok (4) | pass (0) | pass (0) |  |
| tests/charm++/load_balancing/lb_test | ok (6) | pass (2) | pass (2) |  |
| tests/charm++/load_balancing/periodic_lb_broadcast_test | ok (4) | pass (1) | pass (2) |  |
| tests/charm++/load_balancing/lb_userdata_test | ok (6) | pass (0) | pass (1) |  |
| tests/charm++/delegation/1darray | ok (4) | pass (0) | pass (1) |  |
| tests/charm++/sdag | ok (5) | pass (0) | pass (1) |  |
| tests/charm++/ckAllocSysMsgTest | ok (4) | pass (2) | pass (4) |  |
| tests/charm++/method_templates | ok (5) | pass (0) | pass (1) |  |
| tests/charm++/demand_creation | ok (4) | pass (0) | pass (2) |  |
| tests/charm++/createhere_race | ok (3) | pass (1) | pass (1) |  |
| tests/charm++/startupTest | ok (4) | pass (7) | pass (8) |  |
| tests/charm++/topology | ok (3) | pass (1) | pass (1) |  |
| tests/charm++/io | ok (4) | pass (0) | pass (1) |  |
| tests/charm++/sparse | ok (5) | pass (0) | pass (1) |  |
| tests/charm++/reductionTesting/reductionTesting1D | ok (5) | pass (1) | pass (1) |  |
| tests/charm++/reductionTesting/reductionTesting2D | ok (5) | pass (0) | pass (1) |  |
| tests/charm++/reductionTesting/reductionTesting3D | ok (5) | pass (0) | pass (1) |  |
| tests/charm++/partitions | ok (4) | pass (1) | pass (2) |  |
| tests/charm++/charmxi_parsing | ok (18) | pass (2) | pass (6) |  |
| tests/charm++/zerocopy/zc_post_modify_size | ok (4) | pass (1) | pass (1) |  |
| tests/charm++/periodic | ok (4) | pass (6) | pass (8) |  |
| tests/charm++/bombard | ok (3) | pass (1) | pass (3) |  |
| tests/charm++/varTRAM | ok (4) | pass (1) | pass (1) |  |
| tests/charm++/amr_1d_random | ok (4) | pass (1) | pass (2) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/unbounded_migration | ok (4) | pass (0) | pass (1) |  |
| tests/charm++/objid_home | ok (4) | FAIL(rc=2) (0) | FAIL(rc=2) (3) | run1p: /usr/lib/gcc/x86_64-linux-gnu/15/../../../../include/c++/15/bits/stl_vector.h:1263: reference std::vector<long>::operator[](size_type) [_Tp = long, _Alloc = std::allocator<long>]: Assertion '__n < thi; run2p: /usr/lib/gcc/x86_64-linux-gnu/15/../../../../include/c++/15/bits/stl_vector.h:1263: reference std::vector<long>::operator[](size_type) [_Tp = long, _Alloc = std::allocator<long>]: Assertion '__n < thi |
| tests/charm++/objid_sections | ok (3) | pass (1) | pass (1) |  |
| tests/charm++/objid_bound | ok (4) | pass (1) | pass (3) |  |
| tests/charm++/objid_tranche | ok (4) | pass (1) | pass (3) |  |
| tests/charm++/collide | ok (0) | pass (0) | pass (0) | run1p: ran nothing: the test target started no program; run2p: ran nothing: the test target started no program |
| tests/campi | ok (0) | pass (0) | pass (0) | run1p: ran nothing: the test target started no program; run2p: ran nothing: the test target started no program |

Counts: build ok: 34, run1p FAIL: 1, run1p pass: 33, run2p FAIL: 1, run2p pass: 33

Directories with a test target that no aggregator Makefile reaches (not run in tier all): tests/campi/abort, tests/campi/calls, tests/campi/comms, tests/campi/jacobi3d, tests/campi/migrate, tests/campi/neighbor, tests/campi/pingpong, tests/campi/until, tests/charm++/bcast_copies, tests/charm++/cuda/d2dtest, tests/charm++/cuda/gpumigrate, tests/charm++/cuda/hapitest, tests/charm++/load_balancing/lb_test/predictor, tests/charm++/memckpt_rollback, tests/charm++/mpi-interop, tests/charm++/python, tests/charm++/randomTRAM3D, tests/charm++/zerocopy/large_p2p

### Tier ex (85 directories)

| directory | build | run1p | run2p | note |
|---|---|---|---|---|
| examples/charm++/allGather | ok (3) | pass (11) | pass (15) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| examples/charm++/allToAll | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/array_map | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/ckcallback | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/cksequence | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/completion | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/fib | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/fib-coro | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/groupsection | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/heat1d-coro | ok (5) | pass (1) | pass (4) |  |
| examples/charm++/hello/3darray | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/hello/fancyarray | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/hello/darray | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/hello/dgroup | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/hello/group | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/hello/stl_array | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/hello/sdag | ok (3) | pass (0) | pass (1) |  |
| examples/charm++/hello/4darray | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/hello/nodegroup | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/hello/1darray | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/hello/xarraySection | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/immediateEntryMethod | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/integrate | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/integratePUPable | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/integrateArray | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/jacobi2d-1d-decomposition | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/jacobi2d-2d-decomposition | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/jacobi3d-2d-decomposition | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/kmeans | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/leanmd | ok (9) | pass (19) | pass (7) |  |
| examples/charm++/leanmd-coro | ok (12) | pass (54) | pass (13) |  |
| examples/charm++/load_balancing/hello | ok (4) | pass (2) | pass (3) |  |
| examples/charm++/load_balancing/stencil3d | ok (5) | pass (21) | pass (14) |  |
| examples/charm++/load_balancing/kNeighbor | ok (5) | pass (1) | pass (8) |  |
| examples/charm++/manyToMany | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/matmul | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/matmul-coro | ok (5) | pass (1) | pass (3) |  |
| examples/charm++/namespace | ok (9) | pass (0) | pass (0) |  |
| examples/charm++/piArray | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/PUP/STLPUP | ok (4) | pass (0) | pass (3) |  |
| examples/charm++/PUP/HeapPUP | ok (3) | pass (1) | pass (2) |  |
| examples/charm++/PUP/seekBlock | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/PUP/pupDisk | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/PUP | ok (3) | pass (1) | pass (2) |  |
| examples/charm++/NQueen | ok (11) | pass (7) | pass (3) |  |
| examples/charm++/reductions/simple_reduction | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/reductions/typed_reduction | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/reductions/allReduce | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/ring | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/rings | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/speeds | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/sync_square | ok (4) | pass (0) | pass (0) |  |
| examples/charm++/threaded_ring | ok (4) | pass (0) | pass (0) |  |
| examples/charm++/TRAM/aggregateRandomAccessArray | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/TRAM/aggregateRandomAccessGroup | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/unreg/simple_get | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/unreg/simple_put | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/unreg/get_put_pingpong | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/prereg/simple_get | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/prereg/simple_put | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/prereg/get_put_pingpong | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/reg/simple_get | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/reg/simple_put | ok (3) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/reg/get_put_pingpong | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/zerocopy/direct_api/misc/zcpy_immediate | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/zerocopy/entry_method_api/unreg/simpleZeroCopy | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/entry_method_api/unreg/stencil3d | ok (5) | pass (9) | pass (7) |  |
| examples/charm++/zerocopy/entry_method_api/prereg/simpleZeroCopy | ok (4) | pass (1) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_api/prereg/stencil3d | ok (4) | pass (9) | pass (8) |  |
| examples/charm++/zerocopy/entry_method_api/reg/simpleZeroCopy | ok (5) | pass (0) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_api/reg/stencil3d | ok (4) | pass (9) | pass (9) |  |
| examples/charm++/zerocopy/entry_method_api/misc/simpleVec | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/zerocopy/entry_method_bcast_api/unreg/simpleBcast | ok (4) | pass (1) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_bcast_api/prereg/simpleBcast | ok (4) | pass (1) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_bcast_api/reg/simpleBcast | ok (4) | pass (1) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_post_api/unreg/simpleZeroCopy | ok (5) | pass (0) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_post_api/prereg/simpleZeroCopy | ok (5) | pass (0) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_post_api/prereg/nodegroupTest | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/entry_method_post_api/reg/simpleZeroCopy | ok (5) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/entry_method_post_api/reg/nodegroupTest | ok (4) | pass (2) | pass (1) |  |
| examples/charm++/zerocopy/entry_method_post_api/reg/multiplePostedBuffers | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/entry_method_bcast_post_api/unreg/simpleBcastPost | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/entry_method_bcast_post_api/prereg/simpleBcastPost | ok (5) | pass (0) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_bcast_post_api/reg/simpleBcastPost | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/large_readonly | ok (4) | pass (1) | pass (3) |  |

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

- ci: llvm-cov warned that 27152 functions have mismatched data. Expected: every test defines its own `main` and handlers under common names, and header inlines exist in several binaries. To see which: `llvm-profdata show --all-functions <profdata> | grep ':$' | sort | uniq -d`.
- ci+all: llvm-cov warned that 27707 functions have mismatched data. Expected: every test defines its own `main` and handlers under common names, and header inlines exist in several binaries. To see which: `llvm-profdata show --all-functions <profdata> | grep ':$' | sort | uniq -d`.
- ci+all+ex: llvm-cov warned that 29418 functions have mismatched data. Expected: every test defines its own `main` and handlers under common names, and header inlines exist in several binaries. To see which: `llvm-profdata show --all-functions <profdata> | grep ':$' | sort | uniq -d`.
- Denominators move between configurations (header instantiations, build options, which binaries were built), so compare percentages loosely and covered-line counts of one file where it matters.
- Files: report/<label>.profdata, report/<label>-report.txt (llvm-cov report, unmapped paths), report/<label>-summary.json, report/<label>.lcov, report/objects.txt, results-<tier>.tsv, vacuous-<tier>.tsv, logs/<tier>/.
