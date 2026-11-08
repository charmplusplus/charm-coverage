# Charm++ and reconverse coverage

```
date: 2026-11-08 12:29:50 UTC
charm: 16f27646b0
reconverse: ba836e6cbb
compiler: /usr/bin/clang++ (Ubuntu clang version 18.1.3 (1ubuntu1))
build: /home/runner/work/charm/charm/reconverse-linux-x86_64-clang
shapes: 1 2
```

Tiers run: ci (33 directories, 678 s); all (36 directories, 324 s); ex (81 directories, 905 s).
Measured over 160 binaries (every test and example program built, plus libreconverse). Charm++ libraries are static: a source no program links does not count at all (see "Compiled sources absent from every binary").

## Headline

**Charm++, all files (src/ and generated .decl.h/.def.h)**

| tier | lines covered / total | lines % | functions covered / total | functions % | regions covered / total | regions % |
|---|---|---|---|---|---|---|
| ci | 24100 / 84963 | 28.4% | 4356 / 21504 | 20.3% | 14764 / 51106 | 28.9% |
| ci+all | 27833 / 84971 | 32.8% | 5173 / 21505 | 24.1% | 16788 / 51114 | 32.8% |
| ci+all+ex | 33588 / 84970 | 39.5% | 6114 / 21505 | 28.4% | 20127 / 51136 | 39.4% |

**Charm++, hand-written files only (no .decl.h/.def.h)**

| tier | lines covered / total | lines % | functions covered / total | functions % | regions covered / total | regions % |
|---|---|---|---|---|---|---|
| ci | 15740 / 48639 | 32.4% | 2824 / 12714 | 22.2% | 12268 / 36805 | 33.3% |
| ci+all | 18802 / 48647 | 38.6% | 3519 / 12715 | 27.7% | 14033 / 36809 | 38.1% |
| ci+all+ex | 23401 / 48646 | 48.1% | 4209 / 12715 | 33.1% | 16983 / 36828 | 46.1% |

**Reconverse (contrib/reconverse)**

| tier | lines covered / total | lines % | functions covered / total | functions % | regions covered / total | regions % |
|---|---|---|---|---|---|---|
| ci | 4568 / 8767 | 52.1% | 485 / 887 | 54.7% | 4048 / 7329 | 55.2% |
| ci+all | 4705 / 8767 | 53.7% | 504 / 887 | 56.8% | 4161 / 7329 | 56.8% |
| ci+all+ex | 4781 / 8767 | 54.5% | 513 / 887 | 57.8% | 4186 / 7329 | 57.1% |

**Charm++ and reconverse together, hand-written only**

| tier | lines covered / total | lines % | functions covered / total | functions % | regions covered / total | regions % |
|---|---|---|---|---|---|---|
| ci | 20308 / 57406 | 35.4% | 3309 / 13601 | 24.3% | 16316 / 44134 | 37.0% |
| ci+all | 23507 / 57414 | 40.9% | 4023 / 13602 | 29.6% | 18194 / 44138 | 41.2% |
| ci+all+ex | 28182 / 57413 | 49.1% | 4722 / 13602 | 34.7% | 21169 / 44157 | 47.9% |

`ck-convcore-summary` over the ci+all+ex lcov export (src/ck-core and contrib/reconverse/src, source paths only):

```
Summary ck (src/ck-core) (53 files):
	lines......: 69.3% (11019 of 15900 lines)
	functions..: 72.7% (1332 of 1831 functions)
Summary conv (contrib/reconverse/src) (44 files):
	lines......: 53.9% (4500 of 8344 lines)
	functions..: 59.6% (492 of 825 functions)
```

## Per directory (ci+all+ex; ci for reference)

| directory | files | ci+all+ex lines covered / total | ci+all+ex % | ci lines covered / total | ci % |
|---|---|---|---|---|---|
| BUILD (generated in the build directory) | 1 | 2 / 3 | 66.7% | 2 / 3 | 66.7% |
| src/ck-core | 83 | 15523 / 32671 | 47.5% | 14188 / 32675 | 43.4% |
| src/ck-cp | 2 | 0 / 278 | 0.0% | 0 / 278 | 0.0% |
| src/ck-ldb | 73 | 6435 / 18924 | 34.0% | 3307 / 18921 | 17.5% |
| src/ck-perf | 12 | 985 / 2572 | 38.3% | 983 / 2572 | 38.2% |
| src/conv-ccs | 2 | 28 / 293 | 9.6% | 28 / 293 | 9.6% |
| src/conv-core | 10 | 965 / 4257 | 22.7% | 436 / 4248 | 10.3% |
| src/conv-ldb | 1 | 0 / 9 | 0.0% | 0 / 9 | 0.0% |
| src/conv-perf | 7 | 94 / 613 | 15.3% | 94 / 613 | 15.3% |
| src/libs/ck-libs/NDMeshStreamer | 6 | 909 / 2297 | 39.6% | 0 / 2297 | 0.0% |
| src/libs/ck-libs/allGather | 3 | 633 / 1465 | 43.2% | 0 / 1465 | 0.0% |
| src/libs/ck-libs/completion | 3 | 562 / 1140 | 49.3% | 562 / 1140 | 49.3% |
| src/libs/ck-libs/io | 7 | 2889 / 6639 | 43.5% | 2885 / 6639 | 43.5% |
| src/libs/ck-libs/metis | 40 | 1911 / 5861 | 32.6% | 0 / 5861 | 0.0% |
| src/util | 27 | 2652 / 7948 | 33.4% | 1615 / 7949 | 20.3% |
| contrib/reconverse/include | 7 | 273 / 399 | 68.4% | 256 / 399 | 64.2% |
| contrib/reconverse/src | 44 | 4508 / 8368 | 53.9% | 4312 / 8368 | 51.5% |

### Per file: src/ck-core

| file | ci covered / total | ci % | ci+all+ex covered / total | ci+all+ex % |
|---|---|---|---|---|
| CkArray.decl.h [gen] | 179 / 458 | 39.1% | 184 / 458 | 40.2% |
| CkArray.def.h [gen] | 590 / 2030 | 29.1% | 610 / 2030 | 30.0% |
| CkCallback.decl.h [gen] | 53 / 187 | 28.3% | 53 / 187 | 28.3% |
| CkCallback.def.h [gen] | 259 / 842 | 30.8% | 259 / 842 | 30.8% |
| CkCheckpoint.decl.h [gen] | 77 / 290 | 26.6% | 77 / 290 | 26.6% |
| CkCheckpoint.def.h [gen] | 263 / 731 | 36.0% | 263 / 731 | 36.0% |
| CkCheckpointStatus.decl.h [gen] | 3 / 12 | 25.0% | 3 / 12 | 25.0% |
| CkCheckpointStatus.def.h [gen] | 4 / 39 | 10.3% | 4 / 39 | 10.3% |
| CkFutures.decl.h [gen] | 38 / 177 | 21.5% | 38 / 177 | 21.5% |
| CkFutures.def.h [gen] | 104 / 237 | 43.9% | 104 / 237 | 43.9% |
| CkLocation.decl.h [gen] | 180 / 1612 | 11.2% | 185 / 1612 | 11.5% |
| CkLocation.def.h [gen] | 683 / 2061 | 33.1% | 779 / 2061 | 37.8% |
| CkMarshall.decl.h [gen] | 4 / 13 | 30.8% | 4 / 13 | 30.8% |
| CkMarshall.def.h [gen] | 40 / 55 | 72.7% | 40 / 55 | 72.7% |
| CkMemCheckpoint.decl.h [gen] | 0 / 370 | 0.0% | 0 / 370 | 0.0% |
| CkMemCheckpoint.def.h [gen] | 0 / 2246 | 0.0% | 0 / 2246 | 0.0% |
| CkMulticast.decl.h [gen] | 83 / 249 | 33.3% | 84 / 249 | 33.7% |
| CkMulticast.def.h [gen] | 416 / 1897 | 21.9% | 419 / 1897 | 22.1% |
| CkReduction.decl.h [gen] | 131 / 587 | 22.3% | 131 / 587 | 22.3% |
| CkReduction.def.h [gen] | 265 / 741 | 35.8% | 265 / 741 | 35.8% |
| CkSyncBarrier.decl.h [gen] | 40 / 161 | 24.8% | 40 / 161 | 24.8% |
| CkSyncBarrier.def.h [gen] | 122 / 386 | 31.6% | 122 / 386 | 31.6% |
| XArraySectionReducer.h | 0 / 40 | 0.0% | 35 / 40 | 87.5% |
| charm++.h | 202 / 421 | 48.0% | 218 / 421 | 51.8% |
| charm.h | 44 / 56 | 78.6% | 44 / 56 | 78.6% |
| ck.C | 1218 / 1586 | 76.8% | 1231 / 1586 | 77.6% |
| ck.h | 60 / 95 | 63.2% | 70 / 95 | 73.7% |
| ckarray.C | 999 / 1366 | 73.1% | 1036 / 1366 | 75.8% |
| ckarray.h | 230 / 354 | 65.0% | 231 / 354 | 65.3% |
| ckarrayindex.h | 163 / 244 | 66.8% | 181 / 244 | 74.2% |
| ckarrayoptions.C | 85 / 175 | 48.6% | 160 / 175 | 91.4% |
| ckarrayoptions.h | 94 / 166 | 56.6% | 113 / 166 | 68.1% |
| ckcallback-ccs.h | 0 / 3 | 0.0% | 1 / 3 | 33.3% |
| ckcallback.C | 221 / 439 | 50.3% | 261 / 439 | 59.5% |
| ckcallback.h | 116 / 242 | 47.9% | 131 / 239 | 54.8% |
| ckcheckpoint.C | 394 / 546 | 72.2% | 458 / 546 | 83.9% |
| ckcheckpoint.h | 7 / 8 | 87.5% | 7 / 8 | 87.5% |
| ckfutures.C | 131 / 351 | 37.3% | 155 / 351 | 44.2% |
| ckfutures.h | 0 / 28 | 0.0% | 22 / 28 | 78.6% |
| cklocation.C | 1345 / 2641 | 50.9% | 1675 / 2641 | 63.4% |
| cklocation.h | 159 / 185 | 85.9% | 171 / 185 | 92.4% |
| cklocnode.C | 370 / 437 | 84.7% | 370 / 437 | 84.7% |
| cklocnode.h | 13 / 14 | 92.9% | 13 / 14 | 92.9% |
| cklocrec.h | 11 / 13 | 84.6% | 12 / 13 | 92.3% |
| ckmarshall.h | 8 / 8 | 100.0% | 8 / 8 | 100.0% |
| ckmemcheckpoint.C | 4 / 817 | 0.5% | 4 / 817 | 0.5% |
| ckmemcheckpoint.h | 0 / 64 | 0.0% | 0 / 64 | 0.0% |
| ckmessage.h | 2 / 2 | 100.0% | 2 / 2 | 100.0% |
| ckmigratable.h | 4 / 7 | 57.1% | 4 / 7 | 57.1% |
| ckmulticast.C | 722 / 1026 | 70.4% | 808 / 1026 | 78.8% |
| ckmulticast.h | 10 / 11 | 90.9% | 10 / 11 | 90.9% |
| ckobjQ.h | 0 / 9 | 0.0% | 0 / 9 | 0.0% |
| ckrdma.C | 1038 / 1481 | 70.1% | 1137 / 1481 | 76.8% |
| ckrdma.h | 79 / 103 | 76.7% | 82 / 103 | 79.6% |
| ckreduction.C | 871 / 1419 | 61.4% | 1055 / 1419 | 74.3% |
| ckreduction.h | 64 / 111 | 57.7% | 72 / 111 | 64.9% |
| cksection.h | 20 / 33 | 60.6% | 20 / 33 | 60.6% |
| ckstream.h | 9 / 65 | 13.8% | 43 / 65 | 66.2% |
| cksyncbarrier.C | 160 / 167 | 95.8% | 160 / 167 | 95.8% |
| cksyncbarrier.h | 24 / 26 | 92.3% | 24 / 26 | 92.3% |
| debug-charm.C | 1 / 8 | 12.5% | 1 / 8 | 12.5% |
| debug-charm.h | 0 / 5 | 0.0% | 0 / 5 | 0.0% |
| debug-message.C | 44 / 105 | 41.9% | 44 / 105 | 41.9% |
| envelope.h | 183 / 223 | 82.1% | 183 / 223 | 82.1% |
| init.C | 605 / 839 | 72.1% | 607 / 839 | 72.3% |
| init.h | 62 / 73 | 84.9% | 62 / 73 | 84.9% |
| main.C | 3 / 3 | 100.0% | 3 / 3 | 100.0% |
| middle-conv.h | 27 / 43 | 62.8% | 27 / 43 | 62.8% |
| mpi-interoperate.C | 72 / 153 | 47.1% | 72 / 153 | 47.1% |
| msgalloc.C | 101 / 106 | 95.3% | 101 / 106 | 95.3% |
| objid.h | 25 / 30 | 83.3% | 25 / 30 | 83.3% |
| qd.C | 149 / 181 | 82.3% | 149 / 181 | 82.3% |
| qd.h | 44 / 49 | 89.8% | 44 / 49 | 89.8% |
| readonly.h | 41 / 47 | 87.2% | 41 / 47 | 87.2% |
| register.C | 76 / 118 | 64.4% | 79 / 118 | 66.9% |
| register.h | 54 / 83 | 65.1% | 61 / 82 | 74.4% |
| sdag.C | 8 / 8 | 100.0% | 8 / 8 | 100.0% |
| sdag.h | 120 / 204 | 58.8% | 166 / 204 | 81.4% |
| stats.h | 31 / 71 | 43.7% | 31 / 71 | 43.7% |
| waitqd.C | 32 / 32 | 100.0% | 32 / 32 | 100.0% |
| waitqd.decl.h [gen] | 20 / 42 | 47.6% | 20 / 42 | 47.6% |
| waitqd.def.h [gen] | 78 / 111 | 70.3% | 78 / 111 | 70.3% |
| waitqd.h | 1 / 1 | 100.0% | 1 / 1 | 100.0% |

### Per file: contrib/reconverse/src

| file | ci covered / total | ci % | ci+all+ex covered / total | ci+all+ex % |
|---|---|---|---|---|
| backtrace.cpp | 13 / 72 | 18.1% | 13 / 72 | 18.1% |
| barrier.h | 11 / 18 | 61.1% | 11 / 18 | 61.1% |
| ccs/ccs-auth.cpp | 17 / 137 | 12.4% | 17 / 137 | 12.4% |
| ccs/ccs-client.cpp | 0 / 244 | 0.0% | 0 / 244 | 0.0% |
| ccs/ccs-server.cpp | 114 / 292 | 39.0% | 114 / 292 | 39.0% |
| ccs/conv-ccs.cpp | 135 / 284 | 47.5% | 135 / 284 | 47.5% |
| ccs/middle-ccs.cpp | 33 / 79 | 41.8% | 33 / 79 | 41.8% |
| ccs/sockRoutines.cpp | 174 / 448 | 38.8% | 174 / 448 | 38.8% |
| cldb.cpp | 13 / 16 | 81.2% | 13 / 16 | 81.2% |
| cldb.rand.cpp | 128 / 138 | 92.8% | 128 / 138 | 92.8% |
| cmi-shmem-common.h | 33 / 97 | 34.0% | 33 / 97 | 34.0% |
| cmirdmautils.cpp | 81 / 93 | 87.1% | 91 / 93 | 97.8% |
| cmishm.cpp | 8 / 167 | 4.8% | 8 / 167 | 4.8% |
| cmishmem.cpp | 62 / 431 | 14.4% | 62 / 431 | 14.4% |
| collectives.cpp | 477 / 537 | 88.8% | 477 / 537 | 88.8% |
| comm_backend/comm_backend_internal.cpp | 116 / 150 | 77.3% | 116 / 150 | 77.3% |
| comm_backend/comm_backend_internal.h | 1 / 17 | 5.9% | 1 / 17 | 5.9% |
| comm_backend/lci/comm_backend_lci.cpp | 347 / 394 | 88.1% | 350 / 394 | 88.8% |
| comm_backend/lci/comm_backend_lci.h | 2 / 3 | 66.7% | 2 / 3 | 66.7% |
| conv-conds.cpp | 128 / 141 | 90.8% | 133 / 141 | 94.3% |
| conv-rdma.cpp | 213 / 384 | 55.5% | 267 / 384 | 69.5% |
| conv-taskq.cpp | 0 / 49 | 0.0% | 0 / 49 | 0.0% |
| conv-topology.cpp | 213 / 323 | 65.9% | 215 / 323 | 66.6% |
| convcore.cpp | 763 / 1378 | 55.4% | 779 / 1378 | 56.5% |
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
| scheduler.cpp | 74 / 95 | 77.9% | 74 / 95 | 77.9% |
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
| contrib/reconverse/src/ccs/ccs-client.cpp | 0 / 244 | 0.0% |
| contrib/reconverse/src/scheduler_old.cpp | 0 / 215 | 0.0% |
| src/ck-core/CkMemCheckpoint.decl.h [gen] | 0 / 370 | 0.0% |
| src/ck-core/CkMemCheckpoint.def.h [gen] | 0 / 2246 | 0.0% |
| src/ck-cp/PathHistory.decl.h [gen] | 0 / 182 | 0.0% |
| src/ck-ldb/CentralPredictor.C | 0 / 232 | 0.0% |
| src/ck-ldb/GreedyRefineCentralGPULB.C | 0 / 367 | 0.0% |
| src/ck-ldb/LBSimulation.C | 0 / 230 | 0.0% |
| src/ck-ldb/RandomForestModel.h | 0 / 102 | 0.0% |
| src/ck-perf/TraceControlPoints.decl.h [gen] | 0 / 137 | 0.0% |
| src/ck-perf/trace-controlPoints.C | 0 / 137 | 0.0% |
| src/libs/ck-libs/metis/libmetis/mincover.c | 0 / 161 | 0.0% |
| src/libs/ck-libs/metis/libmetis/separator.c | 0 / 106 | 0.0% |
| src/libs/ck-libs/metis/libmetis/sfm.c | 0 / 421 | 0.0% |
| src/util/hilbert.C | 0 / 119 | 0.0% |
| src/util/partitioning_strategies.C | 0 / 305 | 0.0% |
| src/util/simd.h | 0 / 161 | 0.0% |
| src/ck-core/ckmemcheckpoint.C | 4 / 817 | 0.5% |
| src/ck-ldb/RecBipartLB.C | 6 / 582 | 1.0% |
| src/libs/ck-libs/metis/libmetis/balance.c | 7 / 344 | 2.0% |
| src/conv-perf/traceCore.C | 13 / 355 | 3.7% |
| src/conv-perf/charmProjections.C | 7 / 160 | 4.4% |
| contrib/reconverse/src/cmishm.cpp | 8 / 167 | 4.8% |
| src/ck-ldb/RecBipartLB.decl.h [gen] | 8 / 116 | 6.9% |
| contrib/reconverse/src/persist-comm.cpp | 35 / 422 | 8.3% |
| src/conv-core/memory-gnu-internal.C | 171 / 1851 | 9.2% |
| src/libs/ck-libs/metis/libmetis/mcutil.c | 15 / 159 | 9.4% |
| src/conv-ccs/ccs-builtins.C | 28 / 292 | 9.6% |
| src/ck-ldb/MetisLB.decl.h [gen] | 12 / 116 | 10.3% |
| src/ck-core/CkLocation.decl.h [gen] | 185 / 1612 | 11.5% |

## Compiled sources absent from every binary

112 of 246 source files the build compiles (from the CMake DependInfo.cmake lists; LCI and src/xlat-i, the host tool charmxi, left out) appear in no measured binary, either because no program links them or because they hold no instrumentable code in this configuration. They are in no denominator above.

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
src/ck-perf/trace-projections.C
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

### Tier ci (33 directories)

| directory | build | run1p | run2p | note |
|---|---|---|---|---|
| tests/charm++/megatest | ok (72) | pass (3) | pass (5) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/simplearrayhello | ok (4) | pass (0) | pass (2) |  |
| tests/charm++/anytime_migration | ok (4) | pass (0) | pass (2) |  |
| tests/charm++/amr_1d_simple | ok (4) | pass (2) | pass (3) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/dynamic_insertion | ok (4) | pass (2) | pass (3) |  |
| tests/charm++/dynamic_insertion_deletion | ok (5) | pass (0) | pass (0) | run2p: ran nothing: testrun skipped every run (PEs not divisible by 2) |
| tests/charm++/objid_insert | ok (5) | pass (5) | pass (13) |  |
| tests/charm++/objid_wide | ok (4) | pass (41) | pass (79) |  |
| tests/charm++/objid_migrate6 | ok (5) | pass (3) | pass (10) |  |
| tests/charm++/objid_loctable | ok (4) | pass (3) | pass (5) |  |
| tests/charm++/objid_recreate | ok (4) | pass (1) | pass (2) |  |
| tests/charm++/io_sessions | ok (5) | pass (5) | pass (10) |  |
| tests/charm++/groupdep_creator | ok (4) | pass (3) | pass (8) |  |
| tests/charm++/objid_boundrecreate | ok (4) | pass (1) | pass (1) |  |
| tests/charm++/anytime_bcastred | ok (4) | pass (2) | pass (5) |  |
| tests/charm++/objloads | ok (4) | pass (13) | pass (13) |  |
| tests/charm++/delegation/multicast | ok (4) | pass (3) | pass (5) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/atsync_reduction | ok (4) | pass (11) | pass (28) |  |
| tests/charm++/threaded_redn | ok (4) | pass (1) | pass (3) |  |
| tests/charm++/reduction_migrate_ahead | ok (4) | pass (2) | pass (3) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/section_migrate | ok (5) | pass (11) | pass (18) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/qd | ok (4) | pass (2) | pass (3) |  |
| tests/charm++/within_node_bcast | ok (4) | pass (2) | pass (2) |  |
| tests/charm++/zerocopy/zerocopy_with_qd | ok (4) | pass (14) | pass (10) |  |
| tests/charm++/zerocopy/direct_api | ok (4) | pass (1) | pass (2) |  |
| tests/charm++/zerocopy/large_bcast | ok (4) | pass (2) | pass (3) |  |
| tests/charm++/zerocopy/bcast_nonzero_root | ok (4) | pass (3) | pass (5) |  |
| tests/charm++/zerocopy/dereg_and_nodereg | ok (4) | pass (2) | pass (4) |  |
| tests/charm++/zerocopy/zc_post_async | ok (21) | pass (10) | pass (20) |  |
| tests/charm++/zerocopy/pup_buffer | ok (4) | pass (14) | pass (6) |  |
| tests/charm++/bcast_zcpup | ok (4) | pass (1) | pass (3) |  |
| examples/charm++/user-driven-interop | ok (8) | pass (4) | pass (7) |  |
| examples/charm++/hello/local | ok (3) | pass (1) | pass (2) |  |

Counts: build ok: 33, run1p pass: 33, run2p pass: 33

### Tier all (36 directories)

| directory | build | run1p | run2p | note |
|---|---|---|---|---|
| tests/util | ok (1) | pass (0) | pass (2) |  |
| tests/charm++/alignment | ok (3) | pass (1) | pass (2) |  |
| tests/charm++/migratable_threads | ok (3) | pass (1) | pass (1) |  |
| tests/charm++/provisioning | ok (3) | pass (1) | pass (0) |  |
| tests/charm++/load_balancing/lb_test | ok (7) | pass (2) | pass (2) |  |
| tests/charm++/load_balancing/meta_lb_test | ok (4) | pass (2) | pass (3) |  |
| tests/charm++/load_balancing/periodic_lb_broadcast_test | ok (5) | pass (2) | pass (2) |  |
| tests/charm++/load_balancing/lb_userdata_test | ok (6) | pass (0) | pass (2) |  |
| tests/charm++/chkpt | ok (4) | pass (3) | pass (8) |  |
| tests/charm++/delegation/1darray | ok (4) | pass (1) | pass (1) |  |
| tests/charm++/sdag | ok (6) | pass (1) | pass (2) |  |
| tests/charm++/ckAllocSysMsgTest | ok (4) | pass (3) | pass (7) |  |
| tests/charm++/method_templates | ok (5) | pass (1) | pass (2) |  |
| tests/charm++/demand_creation | ok (4) | pass (0) | pass (2) |  |
| tests/charm++/startupTest | ok (5) | pass (7) | pass (10) |  |
| tests/charm++/topology | ok (4) | pass (0) | pass (2) |  |
| tests/charm++/io | ok (4) | pass (1) | pass (1) |  |
| tests/charm++/sparse | ok (5) | pass (0) | pass (2) |  |
| tests/charm++/reductionTesting/reductionTesting1D | ok (6) | pass (0) | pass (2) |  |
| tests/charm++/reductionTesting/reductionTesting2D | ok (6) | pass (1) | pass (1) |  |
| tests/charm++/reductionTesting/reductionTesting3D | ok (6) | pass (1) | pass (1) |  |
| tests/charm++/partitions | ok (4) | pass (2) | pass (1) |  |
| tests/charm++/charmxi_parsing | ok (15) | pass (5) | pass (9) |  |
| tests/charm++/zerocopy/zc_post_modify_size | ok (4) | pass (1) | pass (2) |  |
| tests/charm++/periodic | ok (4) | pass (8) | pass (8) |  |
| tests/charm++/bombard | ok (4) | pass (1) | pass (5) |  |
| tests/charm++/varTRAM | ok (5) | pass (0) | pass (2) |  |
| tests/charm++/amr_1d_random | ok (4) | pass (3) | pass (4) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/unbounded_migration | ok (3) | pass (1) | pass (2) |  |
| tests/charm++/unbounded_restart | ok (4) | pass (2) | pass (5) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| tests/charm++/objid_home | ok (5) | pass (0) | pass (2) |  |
| tests/charm++/objid_sections | ok (4) | pass (0) | pass (2) |  |
| tests/charm++/objid_bound | ok (5) | pass (1) | pass (5) |  |
| tests/charm++/objid_tranche | ok (5) | pass (2) | pass (5) |  |
| tests/charm++/collide | ok (0) | pass (0) | pass (0) | run1p: ran nothing: the test target started no program; run2p: ran nothing: the test target started no program |
| tests/campi | ok (0) | pass (0) | pass (0) | run1p: ran nothing: the test target started no program; run2p: ran nothing: the test target started no program |

Counts: build ok: 36, run1p pass: 36, run2p pass: 36

Directories with a test target that no aggregator Makefile reaches (not run in tier all): tests/campi/jacobi3d, tests/campi/migrate, tests/campi/pingpong, tests/campi/until, tests/charm++/bcast_copies, tests/charm++/cuda/d2dtest, tests/charm++/cuda/gpumigrate, tests/charm++/cuda/hapitest, tests/charm++/load_balancing/lb_test/predictor, tests/charm++/mpi-interop, tests/charm++/python, tests/charm++/randomTRAM3D, tests/charm++/zerocopy/large_p2p

### Tier ex (81 directories)

| directory | build | run1p | run2p | note |
|---|---|---|---|---|
| examples/charm++/allGather | ok (4) | pass (14) | pass (17) | run2p: testrun skipped some runs (PEs not divisible by 2) |
| examples/charm++/allToAll | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/array_map | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/ckcallback | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/cksequence | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/completion | ok (4) | pass (1) | pass (3) |  |
| examples/charm++/fib | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/groupsection | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/hello/3darray | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/hello/fancyarray | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/hello/darray | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/hello/dgroup | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/hello/group | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/hello/stl_array | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/hello/sdag | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/hello/4darray | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/hello/nodegroup | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/hello/1darray | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/hello/xarraySection | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/immediateEntryMethod | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/integrate | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/integratePUPable | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/integrateArray | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/jacobi2d-1d-decomposition | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/jacobi2d-2d-decomposition | ok (6) | pass (0) | pass (2) |  |
| examples/charm++/jacobi3d-2d-decomposition | ok (5) | pass (1) | pass (2) |  |
| examples/charm++/kmeans | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/leanmd | ok (10) | pass (31) | pass (6) |  |
| examples/charm++/load_balancing/hello | ok (4) | pass (2) | pass (4) |  |
| examples/charm++/load_balancing/stencil3d | ok (6) | pass (85) | pass (35) |  |
| examples/charm++/load_balancing/kNeighbor | ok (4) | pass (5) | pass (13) |  |
| examples/charm++/manyToMany | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/matmul | ok (5) | pass (0) | pass (2) |  |
| examples/charm++/namespace | ok (10) | pass (0) | pass (1) |  |
| examples/charm++/piArray | ok (4) | pass (4) | pass (3) |  |
| examples/charm++/PUP/STLPUP | ok (4) | pass (1) | pass (3) |  |
| examples/charm++/PUP/HeapPUP | ok (4) | pass (1) | pass (3) |  |
| examples/charm++/PUP/seekBlock | ok (4) | pass (1) | pass (4) |  |
| examples/charm++/PUP/pupDisk | ok (4) | pass (1) | pass (3) |  |
| examples/charm++/PUP | ok (4) | pass (1) | pass (3) |  |
| examples/charm++/NQueen | ok (12) | pass (18) | pass (8) |  |
| examples/charm++/reductions/simple_reduction | ok (3) | pass (1) | pass (2) |  |
| examples/charm++/reductions/typed_reduction | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/reductions/allReduce | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/ring | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/rings | ok (4) | pass (0) | pass (2) |  |
| examples/charm++/speeds | ok (3) | pass (1) | pass (2) |  |
| examples/charm++/sync_square | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/threaded_ring | ok (4) | pass (0) | pass (1) |  |
| examples/charm++/TRAM/aggregateRandomAccessArray | ok (5) | pass (0) | pass (1) |  |
| examples/charm++/TRAM/aggregateRandomAccessGroup | ok (5) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/unreg/simple_get | ok (3) | pass (2) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/unreg/simple_put | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/unreg/get_put_pingpong | ok (4) | pass (1) | pass (3) |  |
| examples/charm++/zerocopy/direct_api/prereg/simple_get | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/prereg/simple_put | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/prereg/get_put_pingpong | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/reg/simple_get | ok (4) | pass (1) | pass (3) |  |
| examples/charm++/zerocopy/direct_api/reg/simple_put | ok (3) | pass (2) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/reg/get_put_pingpong | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/direct_api/misc/zcpy_immediate | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/entry_method_api/unreg/simpleZeroCopy | ok (5) | pass (1) | pass (4) |  |
| examples/charm++/zerocopy/entry_method_api/unreg/stencil3d | ok (5) | pass (14) | pass (11) |  |
| examples/charm++/zerocopy/entry_method_api/prereg/simpleZeroCopy | ok (5) | pass (1) | pass (4) |  |
| examples/charm++/zerocopy/entry_method_api/prereg/stencil3d | ok (5) | pass (12) | pass (9) |  |
| examples/charm++/zerocopy/entry_method_api/reg/simpleZeroCopy | ok (5) | pass (1) | pass (4) |  |
| examples/charm++/zerocopy/entry_method_api/reg/stencil3d | ok (4) | pass (14) | pass (12) |  |
| examples/charm++/zerocopy/entry_method_api/misc/simpleVec | ok (4) | pass (1) | pass (1) |  |
| examples/charm++/zerocopy/entry_method_bcast_api/unreg/simpleBcast | ok (4) | pass (4) | pass (4) |  |
| examples/charm++/zerocopy/entry_method_bcast_api/prereg/simpleBcast | ok (4) | pass (5) | pass (4) |  |
| examples/charm++/zerocopy/entry_method_bcast_api/reg/simpleBcast | ok (4) | pass (4) | pass (5) |  |
| examples/charm++/zerocopy/entry_method_post_api/unreg/simpleZeroCopy | ok (5) | pass (1) | pass (4) |  |
| examples/charm++/zerocopy/entry_method_post_api/prereg/simpleZeroCopy | ok (5) | pass (1) | pass (4) |  |
| examples/charm++/zerocopy/entry_method_post_api/prereg/nodegroupTest | ok (4) | pass (2) | pass (1) |  |
| examples/charm++/zerocopy/entry_method_post_api/reg/simpleZeroCopy | ok (4) | pass (2) | pass (4) |  |
| examples/charm++/zerocopy/entry_method_post_api/reg/nodegroupTest | ok (4) | pass (1) | pass (2) |  |
| examples/charm++/zerocopy/entry_method_post_api/reg/multiplePostedBuffers | ok (4) | pass (2) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_bcast_post_api/unreg/simpleBcastPost | ok (4) | pass (2) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_bcast_post_api/prereg/simpleBcastPost | ok (4) | pass (2) | pass (3) |  |
| examples/charm++/zerocopy/entry_method_bcast_post_api/reg/simpleBcastPost | ok (5) | pass (1) | pass (3) |  |
| examples/charm++/zerocopy/large_readonly | ok (4) | pass (3) | pass (5) |  |

Counts: build ok: 81, run1p pass: 81, run2p pass: 81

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

- ci: llvm-cov warned that 13713 functions have mismatched data. Expected: every test defines its own `main` and handlers under common names, and header inlines exist in several binaries. To see which: `llvm-profdata show --all-functions <profdata> | grep ':$' | sort | uniq -d`.
- ci+all: llvm-cov warned that 16971 functions have mismatched data. Expected: every test defines its own `main` and handlers under common names, and header inlines exist in several binaries. To see which: `llvm-profdata show --all-functions <profdata> | grep ':$' | sort | uniq -d`.
- ci+all+ex: llvm-cov warned that 23656 functions have mismatched data. Expected: every test defines its own `main` and handlers under common names, and header inlines exist in several binaries. To see which: `llvm-profdata show --all-functions <profdata> | grep ':$' | sort | uniq -d`.
- Denominators move between configurations (header instantiations, build options, which binaries were built), so compare percentages loosely and covered-line counts of one file where it matters.
- Files: report/<label>.profdata, report/<label>-report.txt (llvm-cov report, unmapped paths), report/<label>-summary.json, report/<label>.lcov, report/objects.txt, results-<tier>.tsv, vacuous-<tier>.tsv, logs/<tier>/.
